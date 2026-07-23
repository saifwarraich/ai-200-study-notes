# Integrate backend services for AI solutions — all modules

Source: https://learn.microsoft.com/en-us/training/paths/integrate-backend-services-ai-solutions/
Board: https://miro.com/app/board/uXjVH4niXCY=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Service Bus (row 1)
- Managed AMQP broker: queues (point-to-point) + topics/subscriptions (pub-sub) in a namespace; Entra + managed identity over SAS.
- Patterns: load leveling (queue absorbs bursts, size for average), competing consumers (each msg to exactly one worker), temporal decoupling. Queue depth = KEDA scaling signal.
- Tiers: Standard 256 KB shared vs Premium 100 MB AMQP dedicated (predictable latency, VNet, AZ).
- Queue vs topic: one consumer/pipeline → queue (+sessions for FIFO); fan-out → topic; broker-side SqlRuleFilter/correlation filters on app properties (priority, model_name).
- Messages: JSON body + application properties + system props (message_id dedupe, correlation_id end-to-end tracing/traceparent, TTL for staleness). Claim-check: blob upload + URI-only message. Batch with create_message_batch (handle MessageSizeExceededError).
- Reliability: peek-lock default (at-least-once) vs receive-and-delete; settlements complete/abandon/dead_letter(reason)/defer; max_delivery_count → DLQ (MaxDeliveryCountExceeded); DLQ via sub_queue=DEAD_LETTER — inspect reason/description, fix root cause, resubmit. Locks ≤5 min → AutoLockRenewer or two-phase for long jobs.

## Module 2 — Event Grid (row 2)
- Managed event router; events = notifications + reference, not data. Components: events/sources/topics (system=Azure services, custom=your app, namespace=push+pull/MQTT)/subscriptions/handlers (Functions, Service Bus, Event Hubs, Storage queues, webhooks). Kills polling; fault isolation per subscriber.
- Patterns: BlobCreated → RAG ingestion; stage-transition events between pipeline steps; model lifecycle events (retrained/validated/promoted).
- CloudEvents v1.0: specversion, type (reverse-DNS), source, id (dedupe), subject (hierarchical path), data (ids + resultLocation reference + metadata + small summary). Topic --input-schema cloudeventschemav1_0.
- Filters: --included-event-types · subject begins/ends-with · advanced (≤25: data.confidence NumberGreaterThan 0.9, data.status StringIn flagged).
- Delivery: POST, 200-204 within 30 s; retries exponential 10s→12h (24 h TTL), no retry on 400/413/403; knobs max-delivery-attempts 1-30 + event-ttl 1-1440. Dead-letter to blob (deadLetterReason, lastDeliveryOutcome); handlers idempotent (event id), 503 not 400 for transient, 202 + async for slow work; batching 1-5000 all-or-none. Publish: EventGridPublisherClient + CloudEvent; Entra Data Sender role in prod; REST with aeg-sas-key.

## Module 3 — Azure Functions (row 3)
- Cold start per instance; AI deps amplify. Flex Consumption default (per-function scaling, 512/2048/4096 MB, always-ready warm minimum, 1000 instances) vs Premium (pre-warmed, zero cold start, custom containers); Container Apps hosting for GPU; legacy Consumption retires 2028. Lower concurrency for heavy inference.
- 230 s HTTP timeout (load balancer) → async request-reply: HTTP validates + service_bus_queue_output + 202/status URL; SB-triggered worker unbounded.
- Triggers/bindings: one trigger per function; output bindings for Blob (results/{rand-guid}.json), Cosmos, Service Bus; host.json serviceBus maxConcurrentCalls 1 + maxAutoLockRenewalDuration; no binding → module-level SDK clients with DefaultAzureCredential.
- Identity: identity-based connections (ServiceBusConnection__fullyQualifiedNamespace, CosmosDBConnection__accountEndpoint, AzureWebJobsStorage__accountName) + roles (SB Data Receiver/Sender, Cosmos Built-in Data Contributor, Storage Blob Data Owner). SDK roles: Cognitive Services User / OpenAI User / Search Index Data Reader.
- HTTP keys: anonymous / function (prod baseline, x-functions-key) / host / master (+ system keys for extensions like MCP) — barrier not identity; layer APIM or Easy Auth. Secrets: Key Vault references + App Configuration.
