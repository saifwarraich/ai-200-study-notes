# Module 1 — Deploy containers to Azure Container Apps

Path: AI-200 · Deploy and manage apps on Azure Container Apps
Source: https://learn.microsoft.com/en-us/training/modules/deploy-containers-azure-container-apps/
Board: https://miro.com/app/board/uXjVH4gS-0U=/ (row 1, frames M1-1 … M1-3)
Skipped: Exercise, Module assessment, Summary units.

## M1-1 · Introduction + Container Apps environments (units 1–2)

- Scenario: AI document-processing API (uploads → text extraction → embeddings). Needs fast multi-env deploys, secret rotation without image rebuilds, private registry, safe rollouts, log visibility.
- Container Apps = serverless container runtime: no Kubernetes control plane, revision-based deployments, built-in ingress, Azure-native management.
- **Environment** = logical boundary where apps run: scopes shared networking, internal traffic, and Azure Monitor logging. Group related services together; separate dev/test/prod environments.
- CLI: `az extension add --name containerapp --upgrade` · `az containerapp env create -n aca-env-demo -g rg-aca-demo -l centralus` · `env show` to inspect.
- Ingress: `--ingress external` (public API) vs `--ingress internal` (only reachable inside the environment).
- Design practices: separate by lifecycle · align to networking boundaries · standard naming · plan observability before prod.

## M1-2 · Deploy with CLI + YAML & runtime settings (units 3–4)

- Prep: `az login`, `az upgrade`, containerapp extension, `az provider register --namespace Microsoft.App` + `Microsoft.OperationalInsights`.
- `az containerapp up` — fastest first deploy; creates env/resources, returns FQDN (`--query properties.configuration.ingress.fqdn`). Image repo path must be **lowercase**.
- `az containerapp create -n ai-api -g … --environment … --image … --ingress external --target-port 80` — explicit flow against existing env.
- `az containerapp update --image …:v2` → creates a **new revision**; validate before shifting traffic.
- YAML: `create/update --yaml containerapp.yml` — YAML becomes source of truth, **other flags ignored**. Store in git for reviewable config.
- Env vars: `--env-vars LOG_LEVEL=info FEATURE_EMBEDDINGS=true` on create; `--set-env-vars` on update (adds/updates without clearing).
- Secrets: `az containerapp secret set --secrets embeddings-api-key=…`; Key Vault reference format supported; rotate independently of images.
- Secret → env var: `--set-env-vars EMBEDDINGS_API_KEY=secretref:embeddings-api-key` (YAML: `secretRef:`). Keep secret values out of YAML/shell history.

## M1-3 · Registry authentication + verify deployments (units 5–6)

- Private registry = supply-chain control. Registry config is separate from app config; pull failures show up in logs looking like auth errors.
- Username/password: `az containerapp registry set --server myregistry.azurecr.io --username … --password …` — any registry, manual rotation.
- Managed identity (ACR, prod): `registry set --server … --identity system` + **AcrPull** role. Least privilege, no long-lived creds.
- Inspect: `registry list`, `registry show --server …`.
- Verify workflow: `az containerapp show` (config/ingress/FQDN) → `logs show` (console = app errors; `--type system` = platform; `--follow --tail 30`) → `revision list [--all]` (new revision active + healthy?) → `replica list [--revision X]` (scale-to-zero, crash loops).
- Failure smells: revision won't start after registry change → check pull failure in logs, registry config, AcrPull, image name lowercase + fully qualified. Config missing → env vars on latest revision, secretref name matches, `show` for applied config.

## Remaining modules (pause point)

2. Manage containers in Azure Container Apps — day-two: image updates, revisions, diagnosing failures, resources, logs, health probes.
3. Scale containers in Azure Container Apps — HTTP/TCP/CPU/memory scale rules, KEDA, revision modes, traffic management.
