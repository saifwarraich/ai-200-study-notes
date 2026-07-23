# Develop AI solutions with Azure Database for PostgreSQL — all modules

Source: https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-database-postgresql/
Board: https://miro.com/app/board/uXjVH4nuBPI=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Build and query (row 1)
- Managed community PostgreSQL; compute/storage independent; backups 7–35 d + PITR; tiers Burstable (dev) / General Purpose (prod) / Memory Optimized (big memory). Extensions: pgvector, pg_trgm, hstore. Built-in PgBouncer (GP+MO only) on port 6432.
- Auth: Entra tokens via DefaultAzureCredential (`https://ossrdbms-aad.database.windows.net/.default`) — token = password; native auth → Key Vault + rotate. sslmode verify-full in prod. Public firewall vs private VNet.
- Schema: BIGSERIAL PKs, TIMESTAMPTZ, JSONB metadata, CHECK constraints, FK actions (RESTRICT/CASCADE/SET NULL), junction tables for M:N, composite B-trees (leading columns), transactional DDL.
- Queries: execution order FROM→…→LIMIT (aliases only in ORDER BY); ILIKE, NULLS LAST, COALESCE; JSONB `->`, `->>`, `#>>`, `?`, `@>` (GIN); jsonb_array_elements; keyset pagination `(created_at,id) < (…)`; CTEs + WITH RECURSIVE (depth cap); RETURNING; ON CONFLICT DO UPDATE (EXCLUDED, `xmax=0` = inserted).
- psycopg3: singleton/pool (ConnectionPool), %s params only, timeouts, retry OperationalError/deadlocks, executemany, COPY for 10k+.

## Module 2 — Vector search with pgvector (row 2)
- `CREATE EXTENSION vector`; column `vector(n)` must match model dims (384/1536/3072). Types: vector (float32), halfvec (−50%), sparsevec (HNSW ≤1000 nonzero).
- Operators: `<=>` cosine (text default) · `<->` L2 · `<#>` neg inner product. Insert `[…]::vector`; batch via COPY; re-embed off-peak.
- Indexes: exact scan ok <10k rows. IVFFlat: k-means lists (rows/1000 or sqrt), probes ≈ sqrt(lists), needs data first, rebuild on drift. HNSW: graph m=16, ef_construction 64–200, ef_search 40–200, empty-table OK, incremental, best recall/latency — default choice. Operator class must match query operator (vector_cosine_ops etc.) else Seq Scan — verify with EXPLAIN ANALYZE. DiskANN also available on Azure.
- RAG: source_documents + document_chunks (FK CASCADE, chunk_index, token_count) + B-tree (document_id, chunk_index); chunking fixed/semantic/overlapping; context-window retrieval (neighbors ±1) with token budget via window SUM; citations grouped per document (ROW_NUMBER PARTITION BY); metrics precision/recall/MRR on 20–50 labeled queries.

## Module 3 — Optimize vector search (row 3)
- Compute: 1536-dim × 1M rows = 1.5B flops unindexed; L2 > cosine > inner product cost; fewer dims often enough.
- Memory: shared_buffers ~25% RAM (hit ratio 99%+), work_mem per-session for vector sorts, effective_cache_size ~75%. Planner: random_page_cost 1.1–1.5, effective_io_concurrency 200, parallel costs down. pgvector: ivfflat.probes (default 1!), hnsw.ef_search. Method: baseline → one change → measure → document.
- Layout: 4B × dims (1536 = 6 KB; HNSW +50%); structured columns + B-tree for frequent filters, JSONB + GIN for dynamic; partial + expression indexes; pre-filter (selective) vs post-filter CTE (top-100 then filter); one index per vector column; partition RANGE/LIST/HASH at tens of millions.
- Scale: up (GP 4–8 → MO 8–16 → MO 32+; RAM ≥ index+50%) then out (≤5 async read replicas — monitor lag; route reads) + Redis cache (hot embeddings/precomputed recs, TTL 15–60 min; never arbitrary similarity queries). Alerts CPU>80/mem>90; P95/P99 latency; reserved capacity −65%; drop unused indexes.
