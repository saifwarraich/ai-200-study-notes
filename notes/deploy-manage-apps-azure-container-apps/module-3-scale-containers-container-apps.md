# Module 3 — Scale containers in Azure Container Apps

Path: AI-200 · Deploy and manage apps on Azure Container Apps
Source: https://learn.microsoft.com/en-us/training/modules/scale-containers-azure-container-apps/
Board: https://miro.com/app/board/uXjVH4gS-0U=/ (row 3, frames M3-1 … M3-3)
Skipped: Exercise, Module assessment, Summary units.

## M3-1 · Scaling intro + configure scale rules (units 1–2)

- Scenario: e-commerce order service — spiky HTTP + Service Bus fulfillment; goals: −40% cost, <200 ms at peak.
- Scale definition = **limits** (min/max replicas) + **rules** (triggers) + **behavior** (timing). Powered by KEDA.
- Defaults: 0–10 replicas when ingress enabled and no rules. No ingress + no rule + min 0 = app can never wake up.
- HTTP rule: concurrent requests (15 s window ÷ 15), default 10/replica; `--scale-rule-http-concurrency 50`. TCP rule: concurrent connections (WebSocket, gRPC). Both scale to zero. Jobs can't use HTTP rules.
- CPU/memory rules: KEDA custom (`type: cpu|memory`, Utilization %) — **cannot scale to zero** (needs ≥1 replica to measure). Combine with HTTP/event rules.
- Timing: custom scalers poll 30 s · HTTP/TCP window 15 s · scale-up immediately (0 s window) in steps 1,4,8,16,32… · scale-down/cool-down 300 s, replicas removed at once.
- Multiple rules: scale out when ANY rule threshold is met.
- Billing: active > idle rate > zero (free). Min replicas ≥1 for prod (cold starts), scale-to-zero for dev/intermittent.

## M3-2 · Event-driven scaling with KEDA + custom scalers (units 3–4)

- KEDA ScaledObject pattern: scaler `type` + `metadata` + `auth`; polled every 30 s; scale-to-zero ideal for queue workers.
- Azure-native (MS-maintained): Service Bus, Event Hubs, Storage Queue, Blob, Log Analytics, Monitor. Community: Kafka, Redis, Prometheus, cron, Postgres, MySQL, MongoDB…
- Service Bus: `--scale-rule-type azure-servicebus --scale-rule-metadata queueName= namespace= messageCount=5 --scale-rule-auth connection=sb-connection`. 50 queued ÷ messageCount 5 = 10 replicas. Topics: topicName + subscriptionName.
- Storage Queue: `queueName/accountName/queueLength` — simpler + cheaper; Service Bus for sessions/DLQ/scheduled/throughput.
- Event Hubs: `consumerGroup`, `unprocessedEventThreshold`, `checkpointStrategy: blobMetadata` — partition count caps effective replicas (same for Kafka `lagThreshold`).
- Auth: secrets or managed identity (`--scale-rule-identity <MI resource id>`) — prefer MI in prod (e.g. Service Bus Data Receiver role).
- Cron scaler: `timezone/start/end/desiredReplicas` — pre-scale for known peaks; combine with HTTP for bursts. Multiple active scalers → highest replica count wins.
- Prometheus scaler: `serverAddress/query/threshold` — scale on business metrics (PromQL).
- KEDA→ACA conversion: triggers[].type → --scale-rule-type · metadata → --scale-rule-metadata · TriggerAuthentication → secrets + --scale-rule-auth (or MI) · min/maxReplicaCount → --min/--max-replicas.

## M3-3 · Compute resources + revision modes & traffic (units 5–6)

- Per-container: `--cpu` / `--memory`; default 0.25 core / 0.5 GiB; Consumption max 4 cores / 8 GiB; constraint memory GiB ≥ 2 × CPU cores.
- Over-limit behavior: memory → replica killed/restarted · CPU → throttled. Billing = vCPU-s + GiB-s.
- Consumption = serverless pay-per-use (most workloads). Dedicated workload profiles = reserved VMs: GPU, >4 cores/8 GiB, consistent latency, compliance.
- Capacity math: peak req/s ÷ per-replica capacity → max replicas (e.g. 2000 ÷ 100 = 20 × 0.5 core = 10-core ceiling). Max 1000 replicas/revision. Bigger replicas = coarser steps; start at defaults, size from monitoring.
- Revision-scope changes (image, scale rules, env vars — the `template`) create a new revision; app-scope (secrets, ingress, traffic split) don't. Revisions are immutable snapshots.
- Single mode (default): one active revision, automatic zero-downtime swap after health checks. Multiple mode (`--revision-mode multiple`): several active revisions — canary, blue-green, A/B.
- Traffic split: `az containerapp ingress traffic set --revision-weight app--v1=80 app--v2=20` (weights sum 100, probabilistic). `latest` weight target = auto for CD.
- Labels: named URL always routing to a specific revision, independent of splits — test before splitting; move label = atomic blue-green switch.
- Each active revision scales + bills independently (min replicas each!) — move through canary percentages quickly, deactivate old revisions promptly.
