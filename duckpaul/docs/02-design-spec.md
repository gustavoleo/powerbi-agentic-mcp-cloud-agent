# 02 — DuckPaul Design Spec

> **Plan / spec only — no implementation.** This document maps every component of the
> Power BI agentic template (see [`01-reference-inventory.md`](01-reference-inventory.md))
> to its DuckPaul equivalent and specifies how each part should be built. Code snippets,
> directory trees, and config blocks below are **illustrative design artifacts**, not
> committed implementation.

---

## 1. Vision

DuckPaul is a GitHub template repository that turns the GitHub Copilot cloud agent into an
autonomous **data-warehouse engineer** on **DuckDB**. A human opens an issue ("ingest the
Stripe source", "build the sales mart", "document the warehouse", "standardize naming"),
assigns it to the agent, and reviews the PR. The agent works against a real DuckDB
warehouse through a free, local DuckDB MCP server, governed by skills that enforce team
standards.

**Hard constraints (from project decisions):**

- **Location:** lives in this repo under `duckpaul/` (alongside the Power BI template).
- **No paid services:** default runtime is a **local `.duckdb` file** (or local DuckLake
  catalog). MotherDuck / S3 / cloud are optional opt-ins, never required.
- **User's choice of warehouse-automation tooling:** [**dlt**](https://dlthub.com/) and
  [**Duckle**](https://duckle.org/) are both first-class, plus plain SQL transforms. The
  skills must be **tool-agnostic** and route to whichever the user/repo has adopted.

---

## 2. Component mapping (master table)

| # | Power BI template | DuckPaul equivalent | Notes |
|---|-------------------|---------------------|-------|
| 1 | Runtime: Power BI / Fabric / AS | **DuckDB** in-process OLAP; optional **DuckLake** catalog; optional MotherDuck | Local-first, free |
| 2 | PBIP artifacts (TMDL + PBIR) | **Warehouse-as-code**: dlt pipelines (`.py`), Duckle workspaces (git-friendly, compile-to-SQL), SQL models (`.sql`) + `schema.yml` docs/tests | All text & diff-able |
| 3 | `@microsoft/powerbi-modeling-mcp` | Free **DuckDB MCP** (default `mcp-server-motherduck` in local mode; alt `mcp-server-duckdb`; alt `duckdb_mcp` extension) | §5 |
| 4 | `copilot-instructions.md` | Same file, DuckPaul-aware (layout + skills-first + how to connect the MCP to the local `.duckdb`) | §6 |
| 5 | Skill: semantic-model-authoring | **warehouse-authoring** (router: build / modify / optimize / analyze / scaffold / build-run / refresh) | §7.1 |
| 6 | Skill: semantic-model-documentation | **warehouse-documentation** (schema + ERD + lineage + tests → `documentation/`) | §7.2 |
| 7 | Skill: standardize-naming-conventions | **standardize-naming-conventions** (SQL/warehouse flavored; note: warehouses prefer `snake_case`) | §7.3 |
| 8 | (none — Power BI ingests via M) | **pipeline-authoring** skill (dlt + Duckle ingestion) | §7.4 |
| 9 | BPA quality gate | **data-quality** skill + SQLFluff + dlt schema contracts + data tests | §7.5, §9 |
| 10 | `deploy.yml` → `deploy.py` (fabric-cicd) | `build.yml` → `build.py` (run dlt/Duckle/SQL → materialize `.duckdb` / DuckLake) | §8 |
| 11 | `parameter.yml` (DEV/PRD swap) | `config/environments.yml` (DEV/PRD targets, secrets via env) | §8.3 |
| 12 | `src/Sales.pbip`, `Financials.pbip` demos | `warehouse/` demo: a dlt pipeline + a Duckle workspace + SQL marts over the same sample data | §4 |
| 13 | `.platform` Fabric metadata | (none) — DuckDB has no workspace item identity; replaced by `config/environments.yml` | — |
| 14 | RLS roles (`roles/*.tmdl`) | DuckDB **views / row-policy SQL** + (optional) MotherDuck shares | documented, not enforced engine-side by default |
| 15 | DAX measures | **SQL metrics models** / DuckDB SQL macros (`CREATE MACRO`) + optional semantic layer (e.g., a `metrics.yml`) | §7.1 |

---

## 3. Proposed repository layout (`duckpaul/`)

```text
duckpaul/
├── README.md                         # vision + index (already drafted)
├── docs/
│   ├── 01-reference-inventory.md
│   └── 02-design-spec.md             # this file
│
├── .github/                          # (future) DuckPaul-scoped agent config
│   ├── copilot-instructions.md       # how the agent should work in duckpaul/
│   └── skills/
│       ├── warehouse-authoring/
│       │   ├── SKILL.md
│       │   └── references/
│       │       ├── modeling-guidelines.md        # Kimball star schema in DuckDB
│       │       ├── duckdb-sql-guidelines.md       # DuckDB SQL dialect, types, idioms
│       │       ├── dlt-guidelines.md              # building dlt EL pipelines
│       │       ├── duckle-guidelines.md           # Duckle workspaces & compile-to-SQL
│       │       ├── ducklake-guidelines.md         # DuckLake catalog & lake storage
│       │       ├── naming-conventions.md          # snake_case warehouse standard
│       │       ├── performance-optimization.md    # EXPLAIN ANALYZE, types, partitions
│       │       └── duckdb-mcp-and-cli.md          # MCP ops + duckdb CLI fallbacks
│       ├── warehouse-documentation/
│       │   └── SKILL.md
│       ├── standardize-naming-conventions/
│       │   ├── SKILL.md
│       │   └── references/naming-rules.md
│       ├── pipeline-authoring/
│       │   ├── SKILL.md
│       │   └── references/{dlt-sources.md, duckle-connectors.md}
│       └── data-quality/
│           ├── SKILL.md
│           └── references/test-patterns.md
│
├── warehouse/                        # the "src/" analog — warehouse-as-code
│   ├── ingest/                       # EL layer (user's choice)
│   │   ├── dlt/                       #   dlt pipelines (.py) → raw schema
│   │   └── duckle/                    #   Duckle workspaces (git-friendly project files)
│   ├── transform/                    # T layer — SQL models
│   │   ├── staging/                  #   cleaned/typed 1:1 with sources
│   │   └── marts/                    #   star-schema facts & dimensions
│   ├── metrics/                      # optional semantic layer (macros / metrics.yml)
│   └── schema.yml                    # table/column descriptions + tests (dbt-style)
│
├── config/
│   ├── environments.yml              # DEV/PRD → duckdb path / DuckLake catalog
│   └── .env.example                  # source secrets (never the real .env)
│
├── scripts/
│   ├── build.py                      # orchestrates ingest → transform → test
│   ├── requirements.txt              # duckdb, dlt, sqlfluff, pyyaml, (duckle CLI sep.)
│   └── quality/
│       ├── sqlfluff.cfg              # DuckDB dialect lint config
│       └── rules/                    # custom "BPA"-style warehouse rules
│
└── .gitignore                        # *.duckdb, .dlt/, secrets, duckle caches
```

The built `*.duckdb` / DuckLake data is a **build artifact**, never committed — analogous
to how Power BI does not commit the `.abf` cache.

---

## 4. Demo warehouse (the `src/*.pbip` analog)

To mirror the Sales/Financials demos and make the template immediately runnable, ship one
small end-to-end example exercising **all three** tooling paths so users can see each:

- **Ingest (dlt):** a dlt pipeline loading a public CSV/REST sample (reuse the repo's
  existing `RAW-Sales.csv`-style data) into a `raw` schema in DuckDB.
- **Ingest (Duckle):** an equivalent Duckle workspace that visually loads the same source
  and compiles to SQL — demonstrating the "user's choice" parity.
- **Transform (SQL):** `staging/` models that type/clean, then `marts/` building a
  `fct_sales` fact and `dim_customer` / `dim_product` / `dim_date` dimensions
  (Kimball star schema — the direct analog of the TMDL Sales model).
- **Metrics:** DuckDB `CREATE MACRO` definitions (or a `metrics.yml`) reproducing the
  DAX measures (`sales_amount`, `margin`, `sales_amount_ly`, …) as the semantic layer.
- **Tests:** `schema.yml` with not-null / unique / relationship tests on keys.

---

## 5. The MCP server (free, local, "mix of available")

The Power BI README pastes one MCP block into Copilot settings. DuckPaul does the same
with a **free DuckDB MCP**. Decision: default to **`mcp-server-motherduck` in local-file
mode** (most-maintained, runs fully offline with no MotherDuck token), and document two
drop-in alternatives so the repo isn't locked to one project.

**Default config (local DuckDB, no paid service):**

```json
{
  "mcpServers": {
    "duckdb": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "mcp-server-motherduck",
        "--db-path", "duckpaul/warehouse/build/warehouse.duckdb"
      ],
      "tools": ["*"]
    }
  }
}
```

**Documented alternatives (also free):**

| Server | Launch | Strengths |
|--------|--------|-----------|
| `mcp-server-motherduck` (MotherDuck) | `uvx mcp-server-motherduck --db-path <file>` | Local file or in-memory; MotherDuck optional; best maintained — **default** |
| `mcp-server-duckdb` (ktanaka101) | `uvx mcp-server-duckdb --db-path <file>` | Minimal pure-DuckDB; PyPI; `--readonly` flag for safe analysis |
| `duckdb_mcp` extension (teaguesterling) | `INSTALL duckdb_mcp; LOAD duckdb_mcp;` inside DuckDB | Runs *inside* DuckDB; can also act as MCP client to other servers |
| **Duckle's built-in MCP** | shipped with the Duckle desktop app | Drives Duckle pipelines directly |

The **warehouse-authoring** skill stays **tool-agnostic** about which of these is
registered (mirroring the Power BI skill's "MCP available" logic) and falls back to the
`duckdb` CLI when no MCP is registered (see §7.1 tiers). To keep everything free, the
template **never** requires a MotherDuck token; `--db-path` always points at a local file.

---

## 6. Agent instructions (`copilot-instructions.md`)

Mirror the Power BI file: a short repo orientation plus "**always read the relevant
`SKILL.md` before acting**." Key DuckPaul-specific content:

- Repo layout: `warehouse/` is the source of truth; the `.duckdb` is built, not committed.
- How to connect: register the DuckDB MCP against `duckpaul/warehouse/build/warehouse.duckdb`;
  if the file doesn't exist yet, run `scripts/build.py` (or the relevant skill) to create it.
- Which tooling the repo uses for ingestion (dlt vs Duckle) is **declared once** in
  `config/environments.yml` so the agent doesn't guess.
- Safety: schema-changing DDL goes through SQL models in `warehouse/transform/`, never
  ad-hoc against PRD.

---

## 7. Skills

Skills are the heart of the template. Each is `SKILL.md` + lazy-loaded `references/`,
tool-agnostic, and produces a reviewable PR — exactly like the Power BI skills.

### 7.1 `warehouse-authoring` (← `semantic-model-authoring`)

The flagship router skill. **Workflow selector** routes user intent:

| User wants to… | Workflow |
|----------------|----------|
| Build a new warehouse from scratch | Build & Deploy a New Warehouse |
| Add/edit a source, staging model, mart, or metric | Modify an Existing Warehouse |
| Speed up a slow query/model | Optimize Query Performance |
| Audit the warehouse against best practices | Analyze Best Practices |
| Scaffold the project structure | Scaffold Warehouse Project |
| Materialize/build to a target | Build & Run (DEV/PRD) |
| Reload/refresh data | Refresh / Re-run Pipelines |

**Tool-selection priority** (direct analog of the Power BI 4 tiers):

1. **Tier 1 — DuckDB MCP registered** → use MCP for schema introspection, running queries,
   `EXPLAIN ANALYZE`, validating models against the live `.duckdb`.
2. **Tier 2 — no MCP, files on disk** → edit SQL models / dlt pipelines / Duckle workspaces
   directly and validate with the `duckdb` CLI.
3. **Tier 3 — DuckLake/remote catalog** → connect via DuckLake `ATTACH` and run the same
   SQL round-trip.
4. **Tier 4 — nothing available** → guide the user to install DuckDB + the MCP.

**Reference docs** (lazy-loaded), the DuckDB analogs of the TMDL/DAX references:

- `modeling-guidelines.md` — Kimball star schema, grain, surrogate keys, SCD handling in
  DuckDB; staging→marts layering.
- `duckdb-sql-guidelines.md` — DuckDB SQL dialect, type system, `CREATE MACRO`, friendly
  SQL features (`SELECT * EXCLUDE`, `GROUP BY ALL`), `read_csv`/`read_parquet`.
- `dlt-guidelines.md` — declarative EL, resources/sources, schema evolution & contracts,
  DuckDB destination, incremental loading.
- `duckle-guidelines.md` — Duckle workspace structure, visual→SQL compilation, connectors,
  validation/reject ports, headless execution; how the agent edits/inspects the
  git-friendly workspace files.
- `ducklake-guidelines.md` — when to use a DuckLake catalog vs a single `.duckdb` file;
  snapshots, time travel, multi-writer.
- `naming-conventions.md` — `snake_case`, `fct_`/`dim_`/`stg_`/`raw_` prefixes (note: the
  *opposite* convention to Power BI's human-readable spaced names — see §7.3).
- `performance-optimization.md` — `EXPLAIN ANALYZE`, profiling, type tightening, columnar
  pushdown, partitioned reads, materialization tradeoffs (view vs table).
- `duckdb-mcp-and-cli.md` — MCP operations catalog + `duckdb` CLI fallback recipes.

**Validation checklist** (analog of the TMDL one): models compile/run; keys unique &
non-null; relationships valid; no `SELECT *` in marts; types tightened; tests pass.

### 7.2 `warehouse-documentation` (← `semantic-model-documentation`)

Generate professional Markdown per warehouse/schema into `documentation/`, then open a PR.
Sections:

- **Overview** — schemas, table counts, summary table.
- **Entity-Relationship diagram** — mermaid `erDiagram` from foreign-key / relationship
  metadata (introspected via the MCP or `information_schema`).
- **Tables & Columns** — names, types, descriptions from `schema.yml`.
- **Metrics** — each SQL macro / metric with its definition and business description
  (the DAX-measures analog).
- **Lineage** — source → staging → mart flow, derived from dlt pipeline definitions and
  Duckle workspace graphs and SQL `ref()`-style dependencies.
- **Data sources** — connectors and load config (dlt sources / Duckle inputs).
- **Tests** — which constraints/tests guard each table.

Commit gate identical to the Power BI skill: `git diff --quiet documentation/` → if no
change, stop and report "already up to date."

### 7.3 `standardize-naming-conventions` (← same)

Same 5-phase interactive flow (discover → business context → audit report → apply →
validate) with **cross-file reference updates** — but the rules invert: warehouses
standardize on **`snake_case`** identifiers, layer prefixes (`raw_`, `stg_`, `fct_`,
`dim_`), and consistent grain-based table names. `references/naming-rules.md` encodes:

| Anti-pattern | Rule | Fix |
|--------------|------|-----|
| `CamelCase` / spaces in identifiers | `snake_case` | `NetSales` → `net_sales` |
| No layer prefix on models | prefix by layer | `sales` (mart) → `fct_sales` |
| Ambiguous keys | `_key` / `_id` suffix convention | `cust` → `customer_key` |
| Abbreviations | spell out | `qty` → `quantity` |
| Missing column descriptions | add to `schema.yml` | — |

Critical, as in the original: when renaming a model/column, update **all** downstream SQL
`ref`s, dlt mappings, Duckle workspace references, and `schema.yml` test targets.

### 7.4 `pipeline-authoring` (new — the EL layer)

No Power BI analog (Power BI ingests via M inside the model). This skill owns ingestion and
embodies the **"user's choice"** decision:

- If the repo/issue targets **dlt** → scaffold a dlt source/resource, configure the DuckDB
  destination, set schema contracts, run, and verify row counts into `raw`.
- If it targets **Duckle** → create/inspect a Duckle workspace, wire source→transform→sink,
  validate with reject ports, and confirm the compiled SQL.
- Either path lands data in the `raw` schema; the `warehouse-authoring` skill then builds
  `staging`/`marts` on top.

### 7.5 `data-quality` (new — the BPA analog at model level)

Codifies tests and contracts: not-null, unique, accepted-values, relationship integrity,
freshness, row-count thresholds — expressed in `schema.yml` and/or dlt schema contracts,
runnable in CI. Complements the repo-level lint gate in §9.

---

## 8. CI/CD — `build.yml` → `build.py`

### 8.1 `build.py` (← `deploy.py`)

Orchestrates the warehouse build instead of publishing to Fabric:

1. **Resolve environment** (DEV/PRD) with the same precedence idea: `--target` CLI →
   `.env` → `config/environments.yml`.
2. **Resolve target store**: a local `.duckdb` path (DEV) or a DuckLake catalog / separate
   file (PRD); never a paid service unless explicitly configured.
3. **Ingest**: run the configured dlt pipelines and/or Duckle workspaces into `raw`.
4. **Transform**: execute `staging/` then `marts/` SQL models in dependency order against
   DuckDB.
5. **Test**: run `data-quality` tests + SQLFluff lint; fail the build on violations.
6. **Publish artifact**: upload the built `.duckdb` as a GitHub Actions artifact (and,
   optionally, push to MotherDuck/object storage if the user opts in).

### 8.2 `build.yml` (← `deploy.yml`)

Triggers mirror the original: push to `main` and PRs to `main` (paths `duckpaul/**`), plus
manual `workflow_dispatch` with a DEV/PRD input. Steps: checkout → set up Python 3.13 →
`pip install -r duckpaul/scripts/requirements.txt` (+ install the Duckle CLI if Duckle is
used) → `python duckpaul/scripts/build.py --target <env>`. Environment resolution: PR ⇒
**DEV**, push-to-main ⇒ **PRD** (identical to the Power BI workflow). No Azure login is
needed; secrets are source credentials supplied via repo/Environment secrets.

### 8.3 Environment parametrization (← `parameter.yml`)

`config/environments.yml` declares, per environment, the DuckDB/DuckLake target and which
ingestion tool is active, with source secrets referenced by env-var name (resolved from
GitHub Environment secrets in CI, `.env` locally). This replaces both `parameter.yml`'s
find/replace and `deploy.config`'s workspace map.

---

## 9. Quality gate (← `scripts/bpa/`)

Two layers, both free and CI-runnable:

1. **SQL lint** — **SQLFluff** with the DuckDB dialect (`scripts/quality/sqlfluff.cfg`):
   enforces formatting, no `SELECT *` in marts, explicit casts, identifier casing.
2. **Warehouse best-practice rules** — a small custom rule set (`scripts/quality/rules/`)
   that is the conceptual analog of the BPA JSON rule files: e.g., every mart has a
   declared grain, every fact has tested keys, every public column has a description, no
   unparametrized credentials in pipelines.

These run inside `build.py`/`build.yml` and block merges, giving the same
"standards-enforced PR" guarantee the Power BI BPA provides.

---

## 10. End-to-end agent loop (parity with the original)

1. Human opens an issue: *"Add a `dim_store` dimension and a store-level margin metric."*
2. Agent reads `copilot-instructions.md`, then the `warehouse-authoring` `SKILL.md`.
3. Agent registers/uses the DuckDB MCP against the local `.duckdb` (Tier 1), inspects the
   current schema, and follows the Modify workflow + `modeling-guidelines.md`.
4. Agent edits SQL models (and `schema.yml` tests), validates via MCP/CLI, runs the
   quality gate locally.
5. Agent opens a PR; CI runs `build.yml` (build + lint + tests) against **DEV**.
6. Human reviews; on merge to `main`, CI builds **PRD**.

---

## 11. Open decisions (deferred — not blocking the spec)

These are intentionally left to the user/repo at implementation time:

1. **Default ingestion tool** — dlt vs Duckle as the out-of-the-box demo default (both
   supported regardless; this only sets the example).
2. **Storage** — single `.duckdb` file vs a DuckLake catalog for the warehouse.
3. **Publish target** — keep the built warehouse as a CI artifact only, or also push to
   MotherDuck / object storage (opt-in, would introduce an optional paid/cloud dependency).
4. **Semantic layer** — DuckDB `CREATE MACRO`s vs a `metrics.yml` convention vs an external
   semantic-layer tool for the DAX-measure analog.
5. **RLS** — document-only vs enforce via views/secure shares.

---

## 12. Build order when we proceed to implementation

A suggested sequence for turning this spec into a working template (each is a small PR):

1. Scaffold `warehouse/`, `config/`, `scripts/` + `.gitignore` + `requirements.txt`.
2. Add the demo warehouse (§4) for one ingestion path (the chosen default).
3. Write `copilot-instructions.md` + the **warehouse-authoring** skill (the flagship).
4. Add **warehouse-documentation** + **standardize-naming-conventions** skills.
5. Add **pipeline-authoring** + **data-quality** skills + the second ingestion path.
6. Add `build.py` + `build.yml` + the SQLFluff/rules quality gate.
7. Write the top-level `duckpaul/README.md` "Getting Started" with the MCP config block.
