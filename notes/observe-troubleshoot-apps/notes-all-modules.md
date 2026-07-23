# Observe and troubleshoot apps on Azure — all modules

Source: https://learn.microsoft.com/en-us/training/paths/observe-troubleshoot-apps/
Board: https://miro.com/app/board/uXjVH4gceFw=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Instrument with OpenTelemetry (row 1)
- Observability = internal state from outputs; 3 pillars: metrics (something changed) · traces (where) · logs (why). One AI request crosses gateway→embedding→vector search→LLM.
- OTel = vendor-neutral CNCF standard: APIs + SDKs + instrumentation libs + exporters; instrument once, export anywhere. Span = trace ID (shared) + span ID + parent + name + timestamps + attributes + status; tree/waterfall. W3C traceparent header `00-<traceid>-<parentspan>-01` propagates context; without it traces don't correlate.
- Terminology: SERVER/CONSUMER span → requests table; CLIENT/INTERNAL/PRODUCER → dependencies; trace ID → operation_Id; set_attribute → customDimensions.
- Distro: `pip install azure-monitor-opentelemetry`; `configure_azure_monitor()` once at startup. Auto-collects: requests/urllib3, Flask/Django/FastAPI, psycopg2, Azure SDK, logging module. Connection string via APPLICATIONINSIGHTS_CONNECTION_STRING (code overrides env). Cloud role name = service.namespace + service.name (App Map node); service.instance.id per instance.
- Sampling: sampling_ratio (start 0.05) or traces_per_second (RateLimitedSampler default); OTEL_TRACES_SAMPLER env overrides code; metrics never sampled. Offline cache in temp dir, 48 h retries. Verify: overview charts → Live Metrics (real-time, default on) → KQL.
- Custom spans: tracer = trace.get_tracer(name); `with tracer.start_as_current_span('Name') as span` (auto-end, exception-safe); nested with-blocks auto-parent. Namespaced attributes (embedding.model, llm.response_tokens) → customDimensions. kind=SpanKind.CLIENT for outgoing; INTERNAL default. record_exception + set_status(ERROR) for handled errors.
- Debug: Application Map (node per role, latency/failure %) → end-to-end transaction waterfall (bottleneck obvious) → KQL join requests+dependencies on operation_Id. AI patterns: embedding timeouts, vector-search cold starts, LLM 429 rate limiting, context-window overflow (track llm.prompt_tokens).

## Module 2 — Analyze telemetry with logs and metrics (row 2)
- KQL pipe model: table | where | project | summarize; App Insights scope = requests/exceptions vs workspace = AppRequests. Tables: requests, dependencies, exceptions, traces, customEvents, customMetrics, performanceCounters; shared cols timestamp/operation_Id/cloud_RoleName/customDimensions/itemCount.
- Operators: ago(), has (indexed fast) vs contains (slow), project, take vs top N by; summarize count/avg/percentile, dcount vs count_distinct, bin(timestamp,1h), render timechart/barchart.
- Investigations: sum(itemCount) not count() when sampling on; join on operation_Id (rename cols in subquery pre-join to avoid name1 suffixes); dependency percentiles 50/95/99 by target; failures by resultCode (429 rate limit / 500 server / no-code timeout). Failures + Performance views to start, KQL to go deep.
- Dashboards: pinned metric charts + KQL tiles; scheduled refresh (not real-time); Publish + RBAC on dashboard AND data; 5–10 tiles, descriptive names, Markdown tile with runbooks.
- Workbooks: interactive — parameters {TimeRange}/{ServiceName} (dropdown via KQL, multi-select + in), conditional visibility, grid link drill-down. Dashboards = is it healthy; workbooks = why.
- Alerts: rule = scope + condition + action group + severity 0–4. Log search alerts (any KQL; frequency + window + violations) preferred over metric alerts; p95-threshold queries beat averages. Action groups reusable, ≤5/rule; email/SMS/push/voice + Function/Logic App/webhook/runbook/Event Hub; split by severity; test first. Smart detection = ML baseline for novel anomalies + gradual degradation; combine with manual SLA alerts.
