# 🦆 DuckPaul — Agentic Data Warehouse Automation on DuckDB

> **Status: DESIGN / SPEC ONLY.** This folder currently contains *no implementation* —
> only the planning documents that describe what DuckPaul will be and how it maps,
> piece-for-piece, to the Power BI agentic template in the root of this repository.

DuckPaul is the **DuckDB-native sibling** of
[`powerbi-agentic-mcp-cloud-agent`](../README.md). Where the Power BI template turns
the GitHub Copilot cloud agent into an autonomous *semantic-model* developer, DuckPaul
turns it into an autonomous **data-warehouse engineer** whose runtime is
[DuckDB](https://duckdb.org/).

The same three-part recipe applies:

1. **Warehouse-as-code artifacts** in git (instead of PBIP/TMDL) — the user's choice of
   [**dlt**](https://dlthub.com/) pipelines (Python EL), [**Duckle**](https://duckle.org/)
   visual workspaces (compile-to-SQL ETL), and/or plain SQL transformation models.
2. A **free, local DuckDB MCP server** (instead of the Power BI Modeling MCP) that gives
   the agent programmatic access to schemas, tables, types, relationships, and query plans.
3. **Skills** in `.github/skills/` that encode team standards so every agent-produced PR
   is consistent.

No paid services are required: everything runs against a local `.duckdb` file (or a local
[DuckLake](https://duckdb.org/docs/stable/core_extensions/ducklake) catalog). MotherDuck
cloud, S3, etc. remain *optional* add-ons.

## Documents in this folder

| Document | What it covers |
|----------|----------------|
| [`docs/01-reference-inventory.md`](docs/01-reference-inventory.md) | A detailed inventory of the Power BI template we are cloning — the source-of-truth pattern. |
| [`docs/02-design-spec.md`](docs/02-design-spec.md) | The full DuckPaul design: component-by-component mapping, proposed repo layout, MCP config, skills, CI/CD, quality gate, and open decisions. |

## The mapping at a glance

| Layer | Power BI template | DuckPaul |
|-------|-------------------|----------|
| Runtime / engine | Power BI / Fabric / Analysis Services | **DuckDB** (+ optional DuckLake / MotherDuck) |
| Artifact format | PBIP (TMDL + PBIR) | **dlt** + **Duckle** + **SQL models** (user's choice) |
| MCP server | `@microsoft/powerbi-modeling-mcp` | free **DuckDB MCP** (`mcp-server-motherduck` / `mcp-server-duckdb`) |
| Agent instructions | `.github/copilot-instructions.md` | same file, DuckPaul-aware |
| Skills | model documentation, naming, authoring | warehouse documentation, naming, authoring, pipeline ingestion, data quality |
| CI/CD | `deploy.yml` → `deploy.py` (fabric-cicd) | `build.yml` → `build.py` (dlt/Duckle/SQL → `.duckdb`) |
| Env parametrization | `parameter.yml` (DEV/PRD swap) | `config/environments.yml` (DEV/PRD targets) |
| Quality gate | BPA (Tabular Editor / PBI-Inspector) | **SQLFluff** + dlt schema contracts + data tests |

See [`docs/02-design-spec.md`](docs/02-design-spec.md) for the full treatment.
