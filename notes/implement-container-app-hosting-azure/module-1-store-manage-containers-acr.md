# Module 1 — Store and manage containers in Azure Container Registry

Source: https://learn.microsoft.com/en-us/training/modules/store-manage-containers-azure-container-registry/
Learning path: Implement container application hosting on Azure
Target Miro board: https://miro.com/app/board/uXjVH4g9z0M=/

This file doubles as the build plan for the Miro board: one frame per unit,
left-to-right in unit order. Sticky/text content and diagram specs per frame.

---

## Frame 1 — Introduction

**Stickies (key concepts):**
- Scenario: AI inference service — model serving API + preprocessing service + monitoring sidecar images
- Problem: local builds from workstations → inconsistent builds, unclear versioning, no rollback
- Need: centralized registry, cloud builds, consistent tagging, pipeline integration
- Objectives: registry hierarchy · ACR Tasks cloud builds · tagging/versioning strategies · Azure CLI for image management

---

## Frame 2 — Registries, repositories, and artifacts

**Stickies:**
- ACR = managed, private Docker registry (vs public Docker Hub)
- Capabilities: private storage · geo-replication · Azure service integration (AKS, Container Apps, App Service) · stores Docker images, Helm charts, OCI artifacts
- Tiers: Basic (dev/learning) → Standard (prod storage/throughput) → Premium (geo-replication, private endpoints, content trust)
- Tags are MUTABLE (can move) · Digests are IMMUTABLE (sha256, never change)
- Layers are content-addressable; shared layers deduplicated across images (e.g. common python:3.11 base)
- Pull by tag = human-readable, may drift · Pull by digest = guaranteed reproducibility (prod)
- Addressing: `registry/repository:tag` vs `registry/repository@sha256:...`
- Best practices: namespaces (`production/inference-api`), plan repo structure, geo-replicate for global, monitor storage / purge untagged

**Diagram — Registry hierarchy (tree/flowchart):**
```
Registry (myregistry.azurecr.io)
 ├── Repository (inference-api)         ← same name, many tags; namespaces via "/"
 │     ├── Artifact (image v1.2.0)
 │     │     ├── Tags (v1.2.0, stable)  ← mutable pointers
 │     │     ├── Manifest → sha256 digest (immutable)
 │     │     └── Layers (content-addressable, shared/deduped)
 │     └── Artifact (image v1.1.0)
 └── Repository (production/inference-api)
```

---

## Frame 3 — Build and run images with ACR Tasks

**Stickies:**
- ACR Tasks = cloud builds in Azure; no local Docker needed; consistent env; CI/CD integration; multi-platform (Linux/Windows/ARM64)
- Quick task: `az acr build --registry myregistry --image inference-api:v1.0.0 .` (= docker build + push, in the cloud)
- Build contexts: local directory · Git repo URL · remote tarball
- Trigger types: source commit (webhook + PAT) · base image update (FROM changes) · scheduled (cron)
- `{{.Run.ID}}` variable → unique tag per build run
- Multi-step tasks: YAML — build → push → cmd (test); build-test-push inside ACR
- Test images: `az acr run --cmd '<image> <command>' /dev/null`
- Best practices: run variables in tags · PATs in Key Vault · `az acr task logs` · .dockerignore small context · order Dockerfile for layer cache

**Diagram A — Quick task flow (sequence):**
Developer → `az acr build` → context uploaded to ACR → cloud build → image pushed to registry

**Diagram B — Trigger types (flowchart, 3 branches into "ACR Task run"):**
- Git commit / PR (webhook) ─┐
- Base image updated        ─┼→ ACR Task run → build → push (unique tag {{.Run.ID}})
- Cron schedule             ─┘

**Diagram C — Multi-step task (flow):**
build → push → cmd (run tests) — fail stops pipeline before deploy

---

## Frame 4 — Tag and version images

**Stickies:**
- Stable tags (v1, latest): reused/move on push → good for base images, dev envs, continuous delivery; risk: nodes pull different images
- Unique tags (v1.2.0-build456): never reused → prod deployments, audit trail, rollback, compliance
- SemVer: MAJOR (breaking) . MINOR (backward-compatible feature) . PATCH (fix)
- Layered tags: `:1` → latest 1.x.x · `:1.1` → latest 1.1.x · `:1.1.0` exact
- Unique tag sources: build ID (`build-4567`) · git SHA (`abc123f`) · timestamp (`20260102-143022`) · combined `v1.2.0-build4567-abc123f`
- `latest` pitfalls: inconsistent deployments, unpredictable updates, hard troubleshooting → avoid in prod manifests
- Lock prod images: `az acr repository update --image ... --write-enabled false` (no delete/overwrite, survives retention)
- Cleanup: `acr purge --untagged --ago 30d` via `az acr run`; schedule weekly; Premium tier = registry-level retention policies

**Diagram A — SemVer decision flow:**
Change type? → breaking → bump MAJOR / feature → bump MINOR / fix → bump PATCH

**Diagram B — Stable vs unique tag behavior:**
push new image → stable tag MOVES to new image (old becomes untagged) vs unique tag → new tag added, old preserved → rollback possible

**Diagram C — Image lifecycle:**
build → tag (unique) → deploy → lock (write-enabled false) → retire: unlock → purge untagged (30d)

---

## Frame 5 — Exercise: Build and manage a container image with ACR Tasks

**Stickies:**
- Goal: build & manage images fully in the cloud — no local Docker
- Steps: download starter files → deploy ACR → build & verify with ACR Tasks → manage versions & protect prod images
- Needs: Azure subscription (paid — ACR task runs paused on free credits), VS Code, Python 3.12+, Azure CLI
- ~30 minutes; launch via exercise link in the unit

**Diagram — Exercise flow:**
starter files → `az acr create` → `az acr build` → verify (`az acr run`) → tag versions → lock prod image

---

## Frame 6 — Module assessment (self-check)

**Stickies (Q → A):**
1. Inconsistent workstation builds → controlled env? → **ACR Tasks quick build**
2. Every K8s node must run exact same image even if tag re-pushed? → **Reference by manifest digest**
3. Auto-rebuild app image when PyTorch base image is patched? → **Base image update trigger**
4. Traceability to commit + rollback to any version? → **Unique tags with Git commit SHA**
5. Prevent accidental deletion of prod image? → **Image locking (write-enabled false)**

---

## Frame 7 — Summary

**Stickies:**
- Hierarchy: registry → repository → artifact; manifests/layers/digests = efficient storage + precise identity
- Tags = human-readable (mutable) · digests = immutable (reproducible pulls)
- ACR Tasks: quick tasks on demand · triggers (commit, base image, schedule) · multi-step build-test-push — all cloud, no local Docker
- Versioning: SemVer communicates change; unique tags = deployment consistency; locking protects prod images

---

## Module 2 (next, after pause): Deploy containers to Azure App Service
https://learn.microsoft.com/en-us/training/modules/deploy-containers-azure-app-service/
(units not yet fetched)
