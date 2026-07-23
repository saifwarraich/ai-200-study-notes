# Enhance AI solutions with Azure Managed Redis — all modules

Source: https://learn.microsoft.com/en-us/training/paths/enhance-ai-solutions-azure-managed-redis/
Board: https://miro.com/app/board/uXjVH4nuawk=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Data operations (row 1)
- AMR = Redis Enterprise managed; strategies: data cache (cache-aside + TTL + eviction + Active-Active geo), content cache (static fragments), session store (cookie holds session ID only).
- Tiers by memory:vCPU — Memory Optimized 8:1 (dev/big data) · Balanced 4:1 · Compute Optimized 2:1 · Flash Optimized preview (RAM+NVMe).
- Clients: StackExchange.Redis / Lettuce / node_redis / redis-py; Enterprise clustering = all clients; OSS clustering needs RedisCluster. CROSSSLOT: Enterprise allows DEL/MSET/MGET/EXISTS/UNLINK/TOUCH across slots; Active-Active only MGET/EXISTS/TOUCH; CLUSTER* blocked; FLUSHALL/DB blocked with geo-replication.
- Best practices: small values, pipelining, SCAN not KEYS, hostnames, TLS, co-locate; scale at 75% (memory/CPU/clients/bandwidth). Port 10000; Entra ID via redis-entraid.
- Ops: strings/hashes/lists/INCR; SETEX/EXPIRE/TTL(-1/-2)/PERSIST; TTL guide 1-5m fast → 24h+ static; invalidation: time-based, manual delete on update, cache-aside, SCAN-pattern deletes.

## Module 2 — Event messaging (row 2)
- Pub/sub: channels, PSUBSCRIBE patterns; at-most-once, no persistence, fire-and-forget, high throughput. For cache/model invalidation, config reloads, metrics fan-out, WebSocket push. Limits: offline = lost, no acks/replay/backpressure.
- Streams: durable append-only queue; XADD → XREADGROUP (group+consumer, '>') → XACK; XPENDING/XCLAIM for stuck tasks; XINFO for monitoring; maxlen/XTRIM for memory. Use for inference queues (return job_id), multi-step pipelines, horizontal workers, retryable long ops, history.
- Choosing: pub/sub DUPLICATES to all subscribers (broadcast); consumer groups DISTRIBUTE each message to exactly one worker. Classic mistake: workers on a pub/sub channel = N× duplicate processing. '>' = new messages; id 0 = own pending (recovery). Hybrid: XADD for the work + PUBLISH for the event.

## Module 3 — Vector storage (row 3)
- RediSearch: FT.CREATE with VectorField(name, FLAT|HNSW, {TYPE, DIM, DISTANCE_METRIC}) + prefix-based IndexDefinition; auto-indexes matching keys. Vectors as float32 bytes (tobytes) in hashes; pipeline bulk loads.
- Queries: `*=>[KNN 5 @embedding $query_vec AS score]` + dialect(2); hybrid `@category:{x}=>[KNN…]` (filter first); VECTOR_RANGE threshold queries. Gotchas: DIM mismatch, wrong metric, missing dialect 2.
- Strategy: FLOAT32 standard (FLOAT64 pointless); COSINE text / L2 images / IP pre-normalized; FLAT <10k exact vs HNSW production (95-99% at <10ms); EF_RUNTIME 50→200 accuracy/latency dial — benchmark.
- Hash vs JSON: Hash = binary vector + flat metadata, fastest/lowest memory; JSON = tolist array + nested objects/multi-vector via JSONPath ($.field, as_name), more overhead. Migrate: frombuffer → tolist → json().set + new index.
