# MS Learn → Miro study notes

This repo holds study notes for Microsoft Learn learning paths, mirrored onto Miro boards
(use the Miro MCP tools: `layout_get_dsl` → `layout_create` / `layout_update`).

Boards — one per learning path (course AI-200T00, all 9 paths covered):
- "Implement container application hosting on Azure": https://miro.com/app/board/uXjVH4g9z0M=/
- "AI-200-Deploy and manage apps on Azure Container Apps": https://miro.com/app/board/uXjVH4gS-0U=/
- "AI-200-Deploy and monitor apps on Azure Kubernetes Service": https://miro.com/app/board/uXjVH4nuB_A=/
- "AI-200-Develop AI solutions with Azure Cosmos DB for NoSQL": https://miro.com/app/board/uXjVH4np_BU=/
- "AI-200-Develop AI solutions with Azure DB for PostgreSQL": https://miro.com/app/board/uXjVH4nuBPI=/
- "AI-200-Enhance AI solutions with Azure Managed Redis": https://miro.com/app/board/uXjVH4nuawk=/
- "AI-200-Integrate backend services for AI solutions": https://miro.com/app/board/uXjVH4niXCY=/
- "AI-200-Manage app secrets and configuration": https://miro.com/app/board/uXjVH4n0cZQ=/
- "AI-200-Observe and troubleshoot apps on Azure": https://miro.com/app/board/uXjVH4gceFw=/

## Workflow per module

1. Fetch the module's unit list, then fetch the content units.
2. **Skip Exercise, Module assessment, and Summary units** — content units only.
3. Combine related units: no strict one-frame-per-unit; plan 2–4 frames per module, whatever groups the material best.
4. Build the frames on the board, then save matching markdown notes in `notes/<learning-path-slug>/module-N-<module-slug>.md`.
5. Pause and show the user after each module before continuing to the next.

## Board layout rules

- **One row per module.** Each new module starts on a new row *beneath* the previous module — never continue the same row.
- Frames are `h=1400`. Row 1 (module 1) is centered at `y=0`; each next row is `+1700` on y (300px vertical gap). Row N frame centers: `y=(N-1)*1700`.
- Rows are left-aligned: first frame's left edge at `x=-500` (module 1 starts with frame center `x=0, w=1000`). For `w=1800` frames that means centers at x=400, 2400, 4400, … (200px gap between frames).
- Frames go left-to-right in unit order within the row.
- Frame titles: module 1 used `1. <unit name>`; from module 2 on use `M<module>-<n>. <combined unit names>`.

## Content style rules

- Diagram-first: prefer flowcharts, decision trees (rhombus + labeled branches), and symptom→fix pairs over walls of text. Use connectors wherever there's a process, hierarchy, or relationship.
- Diagram shapes: `size=16` minimum for text (default 14 is too small), generous shape sizes (~w 230–440, h 90–150), `valign=middle`, round_rectangle.
- Sticky notes: short bullet points, one concept per sticky, `shape=rectangle`, w≈340. No long paragraphs.
- Color language used so far: yellow = concept/definition, blue (#AED6F1) = process step, green (#A9DFBF) = outcome/good practice, red (#F5B7B1) = risk/symptom, violet stickies = ops/best practice, #2D9BF0 white-text = central hub node.
- Include real CLI commands and setting names in notes (e.g. `WEBSITES_PORT`, `az acr build`) — that's the exam-relevant material.

## Current board state

Board "Implement container application hosting on Azure" (uXjVH4g9z0M=) — path complete:
- Row 1 (y=0): Module 1 "Store and manage containers in Azure Container Registry" — 7 frames (built before the skip/combine rules; frames 5–7 are Exercise/Assessment/Summary and may be removed on request).
- Row 2 (y=1700): Module 2 "Deploy containers to Azure App Service" — 3 frames (M2-1 x=400, M2-2 x=2400, M2-3 x=4400, all w=1800).

Board "AI-200-Deploy and manage apps on Azure Container Apps" (uXjVH4gS-0U=) — path complete:
- Row 1 (y=0): Module 1 "Deploy containers to Azure Container Apps" — 3 frames.
- Row 2 (y=1700): Module 2 "Manage containers in Azure Container Apps" — 3 frames.
- Row 3 (y=3400): Module 3 "Scale containers in Azure Container Apps" — 3 frames.
- All frames w=1800 at x=400 / 2400 / 4400 per row.

All markdown notes live under `notes/<path-slug>/` (page viewer is `index.html` at repo root).

All remaining AI-200 boards are complete, 3 frames per module row (x=400/2400/4400, w=1800), notes in `notes/<path-slug>/notes-all-modules.md`:
- AKS (uXjVH4nuB_A=): 3 rows — deploy apps / configure apps (ConfigMaps, Secrets, storage) / monitor & troubleshoot.
- Cosmos DB NoSQL (uXjVH4np_BU=): 3 rows — build queries / vector search / optimize performance & consistency.
- PostgreSQL (uXjVH4nuBPI=): 3 rows — build & query / pgvector / optimize vector search.
- Managed Redis (uXjVH4nuawk=): 3 rows — data ops / pub-sub vs Streams / vector storage (RediSearch).
- Backend services (uXjVH4niXCY=): 3 rows — Service Bus / Event Grid / Azure Functions.
- Secrets & config (uXjVH4n0cZQ=): 2 rows — Key Vault / App Configuration (labels, feature flags, KV references).
- Observability (uXjVH4gceFw=): 2 rows — OpenTelemetry instrumentation / telemetry analysis (KQL, dashboards, workbooks, alerts).
