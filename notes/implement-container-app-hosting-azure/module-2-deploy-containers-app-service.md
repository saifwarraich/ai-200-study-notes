# Module 2 — Deploy containers to Azure App Service

Source: https://learn.microsoft.com/en-us/training/modules/deploy-containers-azure-app-service/
Board: https://miro.com/app/board/uXjVH4g9z0M=/ (frames M2-1 … M2-3)
Skipped per preference: Exercise, Module assessment, Summary units.

## M2-1 · Introduction + Deploy containers (units 1–2)

- Scenario: document processing service — one container image across dev/test/prod, only config differs.
- App Service = fully managed container host: scaling, deployment slots, integrated diagnostics.
- Image sources: **ACR** (recommended; Entra ID, managed identity, geo-replication, scanning) or **other registries** (Docker Hub, GHCR, self-hosted — HTTPS + Docker Registry API v2).
- Auth: **managed identity + AcrPull** for prod (system-assigned = tied to app lifecycle; user-assigned = separate resource, shareable). **Admin credentials** = dev only (`az acr update --admin-enabled true`).
- Deploy: `az webapp create --plan … --name … --container-image-name myregistry.azurecr.io/docprocessor:v1` (portal and VS Code Docker extension also work).
- Update release: `az webapp config container set …:v2` → auto restart + pull. Same-tag push NOT detected → restart manually or enable CD.
- CD: `az webapp deployment container config --enable-cd true` → webhook URL; ACR webhook on push triggers restart.
- Pull behavior: initial deploy = all layers · restart = changed layers only · scale-out = each new instance pulls · tier change = fresh infra, full pull.
- Verify: `az webapp show --query defaultHostName`.

## M2-2 · Configure runtime behavior + application settings (units 3–4)

- Startup command replaces Dockerfile CMD (ENTRYPOINT stays): `az webapp config set --startup-file "gunicorn --bind=0.0.0.0:8000 app:application"`; shell form: `/bin/bash -c '…'`.
- Ports: auto-detect only 80/8080; otherwise `WEBSITES_PORT=<port>`. One HTTP port only; platform terminates TLS (container sees HTTP). Node 3000 · Gunicorn 8000 · Spring Boot 8080 · ASP.NET Core 80.
- Persistent storage: off by default; `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` → `/home` persists + shared across instances; logs at `/home/LogFiles`.
- Always-on (Basic+): prevents ~20-min idle unload / cold starts.
- Health check: `healthCheckPath=/health`; ping 1/min; ~10 fails → out of LB rotation; config change restarts app; endpoint returns 200 (check DB/storage → 503 when unhealthy).
- App settings = env vars, encrypted at rest; names: letters/digits/underscores; .NET nested keys `:` → `__`.
- Connection strings: typed prefixes (SQLCONNSTR_, SQLAZURECONNSTR_, MYSQLCONNSTR_, POSTGRESQLCONNSTR_, CUSTOMCONNSTR_); non-.NET → prefer plain app settings.
- Bulk edit: `appsettings list -o json > settings.json` → edit → `appsettings set --settings @settings.json`.
- Slot settings stay with the slot on swap: ENVIRONMENT, env-specific endpoints, feature flags, diagnostics.
- Key Vault refs: `@Microsoft.KeyVault(SecretUri=…)` — needs managed identity + KV read access; no version = latest, refresh ≤24 h (restart = immediate).
- Verify: Kudu `https://<app>.scm.azurewebsites.net/Env`.

## M2-3 · Observe and troubleshoot (unit 5)

- Enable logs: `az webapp log config --docker-container-logging filesystem` → `/home/LogFiles`. Captures app stdout, stderr, framework, platform messages.
- Live: `az webapp log tail` / portal Log stream — all instances, instance ID per line.
- Kudu SCM: env vars, /home file browser, diagnostic ZIP dump. Separate site — not inside the app container (use SSH for that).
- Platform diagnostics → Log Analytics via `az monitor diagnostic-settings create`; categories: AppServiceConsoleLogs, HTTPLogs, PlatformLogs, AppLogs; KQL for queries/alerts.
- SSH: image needs openssh-server on port 2222, root password `Docker!`, sshd started alongside the app; connect via portal SSH.
- Troubleshooting:
  - Fails to start → log stream; image/creds; missing env vars; WEBSITES_PORT mismatch; run locally.
  - 404 → WEBSITES_PORT correct? bind 0.0.0.0 not localhost; routes.
  - Missing env vars → settings saved? Kudu /Env; typos.
  - Slow cold starts → always-on; smaller image (multi-stage); defer heavy init.
