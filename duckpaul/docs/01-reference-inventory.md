# 01 — Reference Inventory: the Power BI template we are cloning

This document is the detailed inventory of
[`powerbi-agentic-mcp-cloud-agent`](../../README.md). It is the **source-of-truth
pattern** that DuckPaul reproduces for DuckDB. Read this first; the design spec in
[`02-design-spec.md`](02-design-spec.md) maps every item below to a DuckPaul equivalent.

## 1. What the template is

A **GitHub template repository** that lets the **GitHub Copilot cloud coding agent** act
as an autonomous Power BI developer. The human opens a GitHub issue ("document the Sales
model", "standardize naming"), assigns it to the agent, and reviews the pull request the
agent returns. Tasks are executed against real Power BI semantic models through an MCP
server, governed by curated "skills."

## 2. The reusable architecture

| Layer | Implementation in the repo | Responsibility |
|-------|----------------------------|----------------|
| Runtime / engine | Power BI / Microsoft Fabric / Analysis Services | Where models live and execute |
| Artifact format | PBIP — TMDL (model) + PBIR (report), text-based, diff-friendly | Source of truth committed to git |
| MCP server | `@microsoft/powerbi-modeling-mcp` (stdio, launched via `npx`) | Programmatic CRUD over tables, measures, relationships, RLS |
| Agent instructions | `.github/copilot-instructions.md` | Repo orientation + "always read the relevant SKILL.md first" |
| Skills | `.github/skills/*/SKILL.md` + `references/` | Tool-agnostic, standard-enforcing workflows |
| CI/CD deploy | `.github/workflows/deploy.yml` → `scripts/deploy.py` | Publish artifacts to DEV/PRD environments |
| Quality gate | `scripts/bpa/` | Best-Practice-Analyzer rules for models and reports |

## 3. File-by-file inventory

### 3.1 Source artifacts — `src/`

Two demo PBIP projects (`Sales`, `Financials`):

- `src/Sales.pbip`, `src/Financials.pbip` — Power BI Desktop entry points.
- `src/*.SemanticModel/definition/` — TMDL definition:
  - `model.tmdl`, `database.tmdl`, `relationships.tmdl`, `expressions.tmdl` (shared M
    parameters, including an `Environment` parameter used for DEV/PRD swapping).
  - `tables/*.tmdl` — one file per table. Each contains `///` descriptions, `measure`
    declarations (DAX + `formatString` + `displayFolder`), `column` declarations
    (`dataType`, `sourceColumn`, `summarizeBy`, `displayFolder`), and a `partition` with
    the Power Query (M) source code.
  - `roles/*.tmdl` — row-level security (RLS) filters.
  - `cultures/*.tmdl` — translations (en-US, pt-PT).
  - `perspectives/`, `diagramLayout.json`, `.pbi/editorSettings.json`.
- `src/*.Report/definition/` — PBIR report definition: `report.json`,
  `pages/*/page.json`, `pages/*/visuals/*/visual.json`, plus themes under
  `StaticResources/`.
- `.platform` files — Fabric git-integration metadata (`type`, `displayName`, `logicalId`).
- `src/parameter.yml` — `fabric-cicd` rules that, at deploy time, find-and-replace the
  `Environment = "DEV"` M expression and swap the active report page per environment.

### 3.2 Agent configuration — `.github/`

- `copilot-instructions.md` — repo layout overview; instructs the agent to connect to a
  model via the MCP `database_operations` `ConnectFolder` operation and to **read the
  relevant `SKILL.md` before acting**.
- `skills/semantic-model-documentation/` — generates Markdown docs (overview, mermaid
  ERD, measures with DAX, RLS, data sources) into `documentation/`, then opens a PR.
  Single `SKILL.md`.
- `skills/standardize-naming-conventions/` — 5-phase interactive workflow (discover →
  business context → audit report → apply renames with **cross-file DAX reference
  updates** → validate). Reference file `references/naming-rules.md`.
- `skills/semantic-model-authoring/` — the largest skill. A **workflow router**
  (`SKILL.md`) selecting among Build, Modify, Optimize-DAX, Analyze-best-practices,
  Export-to-PBIP, Deploy-to-Fabric, Refresh, Manage. It defines a **4-tier
  tool-selection priority** (Tier 1 MCP → Tier 2 direct TMDL edit → Tier 3 Fabric REST
  API → Tier 4 Desktop) and lazy-loads 8 reference docs:
  `modeling-guidelines.md`, `naming-conventions.md`, `direct-lake-guidelines.md`,
  `tmdl-guidelines.md`, `pbip.md`, `dax-guidelines.md`,
  `dax-performance-optimization.md`, `semantic-model-rest-api.md`.

### 3.3 Deployment & quality — `scripts/`

- `deploy.py` — resolves the target workspace by environment (precedence: `--workspace_name`
  CLI → `.env` in CWD → `scripts/deploy.config`), authenticates with Azure
  (`AzureCliCredential` for SPN, `InteractiveBrowserCredential` otherwise), and calls
  `fabric_cicd.publish_all_items` scoped to `SemanticModel` and `Report` items in `./src`.
- `deploy.config` — `PBI_WORKSPACE_DEV` / `PBI_WORKSPACE_PRD` mappings (dotenv format).
- `requirements.txt` — `fabric-cicd`, `python-dotenv`, `azure.identity`.
- `bpa/bpa.ps1` — downloads Tabular Editor + PBI-Inspector and runs them against the
  source, using rule sets `bpa-rules-semanticmodel.json` and `bpa-rules-report.json`.

### 3.4 CI — `.github/workflows/deploy.yml`

Triggers on push to `main` and PRs to `main` (paths `src/**`), plus manual
`workflow_dispatch` (workspace + DEV/PRD inputs). Steps: checkout → set up Python 3.13 →
`pip install -r scripts/requirements.txt` → Azure login (`AZURE_CREDENTIALS` secret) →
run `deploy.py`. Environment resolution: PR-to-main ⇒ **DEV**, push-to-main ⇒ **PRD**.

### 3.5 Misc

- `.gitignore` — excludes `.pbi/localSettings.json` and `.pbi/cache.abf`.
- `media/` — screenshots for the README walkthrough.

## 4. Design principles worth preserving

1. **Text artifacts in git** — everything diff-able and PR-reviewable.
2. **MCP gives the agent live engine access**, not just file editing.
3. **Skills encode standards**, are tool-agnostic, and **lazy-load** heavy reference docs.
4. **Environment parametrization** (DEV/PRD) handled declaratively at deploy time.
5. **Human-in-the-loop**: every change arrives as a PR, guarded by a **best-practices
   quality gate**.
6. **Tiered tool selection** — prefer the richest tool (MCP) but degrade gracefully to
   file editing / REST when it is unavailable.
