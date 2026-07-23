# Develop AI solutions with Azure Cosmos DB for NoSQL — all modules

Source: https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-cosmos-db/
Board: https://miro.com/app/board/uXjVH4np_BU=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Build queries (row 1)

- Hierarchy: Account (endpoint, consistency, regions) → Database (namespace, shared throughput) → Container (unit of scale, partition key, schema-agnostic) → Item (id + PK = identity; _etag optimistic concurrency, _ts).
- Partition key: high cardinality, in every doc, immutable after creation. userId/categoryId good; boolean/date = hot partitions.
- Throughput: manual (min 400 RU/s) vs autoscale (10–100% of max, min max 1000); DB-shared (≤25 containers) vs container-dedicated.
- RUs: point read ~1 RU/KB, write 5–10, queries vary; drivers = size, indexing, consistency, complexity, fan-out. Watch `x-ms-request-charge`.
- SDK: singleton CosmosClient; Entra ID + DefaultAzureCredential + RBAC for prod; create_*_if_not_exists idempotent. Writes: create_item (409 if exists) / upsert_item / replace_item + if_match=_etag. Point read = read_item(id, pk).
- Queries: SQL over JSON; parameterize (@param); single-partition (PK in filter / partition_key=) vs cross-partition fan-out; VALUE projections; aggregates; ARRAY_CONTAINS + JOIN for arrays; max_item_count + by_page() + continuation tokens.

## Module 2 — Vector search (row 2)

- Embeddings stored next to metadata in the same doc (ada-002 = 1536 dims). Enable: `az cosmosdb update --capabilities EnableNoSQLVectorSearch`.
- Vector policy (immutable, at creation): path, dataType (float32/16, int8/uint8), dimensions, distanceFunction (cosine for OpenAI; dotproduct on normalized; euclidean niche). Exclude /embedding/* from range indexes.
- Vector index types: flat (exact, ≤505 dims) · quantizedFlat (≤4096, ~50k/partition) · diskANN (millions, prod). 1000-vector minimum for the latter two.
- Query: `SELECT TOP N …, VectorDistance(c.embedding, @queryVector) AS score FROM c ORDER BY VectorDistance(...)`; same embedding model for query + docs; threshold WHERE > 0.7; brute force = VectorDistance(..., true) for eval only. TOP N: RAG 5–10, search 10–20, recs 3–5.
- Filters combine in the same query (pre vs post-filtering by optimizer); hybrid = ORDER BY RANK RRF(VectorDistance, FullTextScore, [weights]); multi-vector RRF.
- Change feed (on by default): push = Azure Functions cosmos_db_trigger + lease container (checkpoints/coordination/failover); pull = query_items_change_feed + continuation. Refresh embeddings only when content changed (content hash); batch API calls; idempotent handlers.

## Module 3 — Optimize query performance (row 3)

- Default policy indexes everything; selective = excludedPaths /* + include queried props only. Paths: /prop/? scalar, /array/[], most specific wins. id+_ts always indexed; PARTITION KEY NOT auto-indexed — include it.
- Index types: range (equality/range/ORDER BY/CONTAINS), composite (multi-prop sort + filters: equality first, one range last; exact order/direction or full reverse), spatial, vector, tuple (/chunks/[]/{position,tokens}/?).
- Filter+sort trick: add filter prop into ORDER BY to hit a composite index.
- Strategy loop: catalog query patterns → populate_query_metrics (index utilization, retrieved vs output) → index only what's queried + top 5–10 composites → re-measure. Write-heavy = minimal indexes; read-heavy (most AI) = comprehensive. Transformations async: add new → wait → remove old.
- Vector tuning: quantizationByteSize (1–512), indexingSearchListSize (diskANN 10–500, default 100); defaults fine. Coordinate metadata range indexes for pre-filtering. Vector policy immutable → model/dims change = new container.
- Consistency: Strong (2× read RU, no multi-write) · Bounded staleness (K/T bound, 2×) · Session (default; read-your-writes via x-ms-session-token, 1×) · Consistent prefix · Eventual (cheapest; analytics + vector search). Separate clients per consistency need; PBS metric validates eventual freshness.
