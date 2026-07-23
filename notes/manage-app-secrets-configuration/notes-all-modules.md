# Manage app secrets and configuration — all modules

Source: https://learn.microsoft.com/en-us/training/paths/manage-app-secrets-configuration/
Board: https://miro.com/app/board/uXjVH4n0cZQ=/ (row per module). Exercise/assessment/summary units skipped.

## Module 1 — Azure Key Vault (row 1)
- Object types: secrets (arbitrary strings ≤25 KB — API keys, conn strings), keys (crypto ops, key never leaves vault), certificates (TLS lifecycle). Vault URI https://name.vault.azure.net.
- Zero-credential loop: managed identity → DefaultAzureCredential → SecretClient.get_secret() — no secret in code/config/env. RBAC data-plane roles: Key Vault Secrets User (read), Secrets Officer (manage), Administrator; store-level assignment.
- Versioning: every set_secret creates a new version with its own URI; no version = latest. Rotation strategies: manual, dual-credential (two secrets, rotate one while other serves), automated via Event Grid SecretNearExpiry → Function rotates + set_secret.
- Retry on auth failure = pick up rotated secret: catch 401/403 → re-fetch secret → rebuild client once.
- Soft delete (retain 7–90 d, recoverable) + purge protection (nothing hard-deleted until retention ends) — enable both in prod.
- Throttling: ~4000 GET/10 s per vault → cache secrets in memory with TTL (time-based), Event Grid SecretNewVersionCreated to invalidate early, exponential backoff on 429. Cache scope: process-wide singleton preferred.

## Module 2 — Azure App Configuration (row 2)
- Central key-value store; settings out of code, update without redeploy. Setting = key (≤10 KB with value, hierarchical OpenAI:Endpoint) + value + label + content type + tags.
- Provider library azure-appconfiguration-provider: load(endpoint, credential) → dict-like config; SettingSelector(key_filter, label_filter) — multiple selectors, LAST wins; trim_prefixes. RBAC: App Configuration Data Reader (app) / Data Owner (operators).
- Dynamic refresh: refresh_on=[WatchKey("Sentinel")] + refresh_interval; operator updates settings THEN sentinel; config.refresh() in request loop reloads whole config consistently.
- Labels: same key, per-env values (null label = default); composition = load null-label selector first, env-label selector second → overrides. No env-suffixed keys or per-env files.
- Feature flags: .appconfig.featureflag/ prefix (abstracted); featuremanagement lib → FeatureManager(config).is_enabled("Flag"); feature_flags_enabled=True + feature_flag_refresh_enabled=True (flag/setting refresh independent, both on refresh()). Patterns: progressive model rollout, kill switch, A/B testing, staged pipeline activation.
- Key Vault references: App Config stores URI pointer (content type keyvaultref+json), never the value; provider resolves via keyvault_credential — one load() → flat dict from both sources. Omit secret version → latest → rotation-friendly. Roles: Data Reader on store + Key Vault Secrets User on each vault. secret_refresh_interval (e.g. 7200 s) independent of refresh_interval; each resolution hits Key Vault — mind limits.
- Placement: value grants access → Key Vault (via reference); controls behavior → App Config. Anti-patterns: secrets directly in App Config, non-secrets in Key Vault, duplicating values in both (drift), hard-coding.
