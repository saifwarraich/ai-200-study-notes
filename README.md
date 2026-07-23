# AI-200 study notes

My personal notes for preparing for the **AI-200** exam, from the Microsoft Learn
course **AI-200T00 — Develop AI cloud solutions on Azure**.

Each of the 9 learning paths is condensed into:

- a **visual Miro board** (diagrams, decision trees, exam-relevant CLI commands and settings), and
- a matching **markdown notes** file in this repo.

> Unofficial, personal revision material — not affiliated with or endorsed by Microsoft.

## Viewer

[`index.html`](index.html) is a single-page viewer: a top bar with the current path name,
an **All paths** grid, and the selected Miro board embedded in an iframe. Open it locally
or publish it with GitHub Pages (see below).

## Repo layout

```
├── index.html   # the board viewer
├── README.md
├── CLAUDE.md    # project instructions + board state (used with Claude Code)
└── notes/       # markdown notes, one folder per learning path
```

## How these notes were made

I built them with **Claude Code** driving the **Miro MCP** server, working one path at a
time. Per module:

1. **Fetch** the module's unit list from Microsoft Learn, then pull each content unit
   (skipping _Exercise_, _Module assessment_, and _Summary_ units).
2. **Condense** the material into 2–4 board frames per module — diagram-first: flowcharts,
   decision trees, and symptom→fix pairs over walls of text, keeping the exam-relevant CLI
   commands and setting names.
3. **Build** the frames on the path's Miro board (`layout_get_dsl` → `layout_create`), one
   row per module.
4. **Write** the matching markdown into `notes/<path-slug>/`.

The style and layout rules that guided this (colors, frame sizing, one-row-per-module, what
to skip) live in [`CLAUDE.md`](CLAUDE.md), so the process is repeatable and consistent across
all nine boards.

## Paths & notes

| #   | Path                                                | Notes                                                                              |
| --- | --------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1   | Implement container application hosting on Azure    | [notes](notes/implement-container-app-hosting-azure/)                              |
| 2   | Deploy and manage apps on Azure Container Apps      | [notes](notes/deploy-manage-apps-azure-container-apps/)                            |
| 3   | Deploy and monitor apps on Azure Kubernetes Service | [notes](notes/deploy-monitor-apps-azure-kubernetes-service/notes-all-modules.md)   |
| 4   | Develop AI solutions with Azure Cosmos DB for NoSQL | [notes](notes/develop-ai-solutions-azure-cosmos-db/notes-all-modules.md)           |
| 5   | Develop AI solutions with Azure DB for PostgreSQL   | [notes](notes/develop-ai-solutions-azure-database-postgresql/notes-all-modules.md) |
| 6   | Enhance AI solutions with Azure Managed Redis       | [notes](notes/enhance-ai-solutions-azure-managed-redis/notes-all-modules.md)       |
| 7   | Integrate backend services for AI solutions         | [notes](notes/integrate-backend-services-ai-solutions/notes-all-modules.md)        |
| 8   | Manage app secrets and configuration                | [notes](notes/manage-app-secrets-configuration/notes-all-modules.md)               |
| 9   | Observe and troubleshoot apps on Azure              | [notes](notes/observe-troubleshoot-apps/notes-all-modules.md)                      |
