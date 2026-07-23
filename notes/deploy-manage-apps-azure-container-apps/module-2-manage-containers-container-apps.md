# Module 2 — Manage containers in Azure Container Apps

Path: AI-200 · Deploy and manage apps on Azure Container Apps
Source: https://learn.microsoft.com/en-us/training/modules/manage-containers-azure-container-apps/
Board: https://miro.com/app/board/uXjVH4gS-0U=/ (row 2, frames M2-1 … M2-3)
Skipped: Exercise, Module assessment, Summary units.

## M2-1 · Day-two intro + update images & manage revisions (units 1–2)

- Scenario: PDF API + OCR/classification worker, multiple pushes/day; a revision fails probes while the old one keeps serving — diagnose fast, keep history clean, no shell access.
- Tags vs digests: tags (dev/staging) mutable = fast iteration; digests `@sha256:` immutable = prod traceability (prove which build served during an incident).
- Update: `az containerapp update --image <registry>/<repo>@sha256:<digest>` → new revision; confirm with `az containerapp show --query properties.template.containers`.
- Revision modes: Single = one active (simple) · Multiple = canary + traffic splitting. "Active" = can receive traffic; inactive revisions preserved for evidence/rollback.
- Toolbox: `revision list -o table` · `revision show` (compare working vs failing) · `revision deactivate` (stop traffic, keep evidence) · delete = hygiene only.
- Inactive revisions auto-purge beyond 100; tune with `--max-inactive-revisions`.

## M2-2 · App lifecycle + logs & troubleshooting (units 3–4)

- Stop (`az containerapp stop`) = explicit guarantee no replicas run; start resumes. Scale-to-zero is automatic and different.
- Restart clears stuck state (deadlocks, transient deps) — pair with logs; models reload at startup so restarts = cold starts.
- Scope: one bad release → deactivate that revision; stop/start are app-wide.
- Log streaming: `az containerapp logs show --follow` — reproduce while streaming.
- Log design for AI: request ID · revision/build ID · model version · latency breakdown. Metadata only — never raw prompts/documents.
- Incident workflow: 1) `revision list --query "[].{name:name,active:properties.active,health:properties.healthState}"` 2) stream logs during repro/startup 3) compare working vs failing config 4) targeted fix → new revision ready.
- Failure patterns: image pull failure (creds/ref) · port mismatch · missing env vars/secrets · probe failure (path/startup time) · resource pressure (OOM kill, CPU throttle).

## M2-3 · Health probes + resource & scaling optimization (units 5–6)

- Readiness = "can this replica take traffic now?" → fail = removed from routing (guards model loading/warmup). Liveness = "healthy enough to keep running?" → fail = restart. Aggressive liveness = restart storms + cold starts.
- Probe failures are usually config: wrong port · wrong path · timeout too short for model load · startup dependency down.
- YAML pattern: `probes:` Readiness `httpGet /health/ready:8080, initialDelaySeconds 20, period 10, timeout 2, failures 3`; Liveness `/health/live:8080, initialDelay 60…`. Model loads at startup → raise initialDelaySeconds + failureThreshold.
- Sizing: `az containerapp update --cpu <cores> --memory <size>`. Total cost = per-replica size × replica count.
- Size for the bottleneck: CPU throttling/latency under concurrency → more CPU · OOM restarts → more memory · cold starts hurt → min replicas > 0 (baseline cost up).
- Change one variable at a time; reassess after every model change (startup, memory, latency all shift).
