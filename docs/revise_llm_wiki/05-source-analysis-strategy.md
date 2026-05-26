# 05. Source Analysis Strategy

This document preserves the useful parts of the earlier read-only source-analysis strategy that informed the LLM Wiki replacement plan. It is not the product PRD; it is the analysis method used to avoid missing workflow contracts and downstream dependencies.

## Purpose

Before replacing Zep, perform a workflow-first static source analysis of MoneyBall/MiroFish so implementation work does not miss frontend/backend contracts, status lifecycles, persistence paths, or downstream graph consumers.

## Scope

- Static review only.
- No source edits.
- No server/app execution.
- No tests, builds, migrations, upload jobs, simulations, or package commands unless explicitly authorized later.
- Allowed: file listing, targeted file reads, text search, AST/symbol search, package/config/documentation reads.

## Principles

1. **Workflow-first truth source** — trace user/business workflows before cataloging all files.
2. **Bounded completeness guardrail** — use a lightweight inventory pass to catch orphaned or indirectly coupled files.
3. **Payload-level specificity** — identify exact payload fields, status values, persistence keys, and producer/consumer relationships where statically knowable.
4. **Confidence discipline** — label claims as `confirmed`, `likely`, `unknown`, or `ruled out`.
5. **No runtime claims from static evidence** — static review can identify probable behavior and contradictions, not runtime success.

## Analysis phases

### Phase 0 — Establish read-only controls

Record allowed/forbidden actions and keep findings grounded in static evidence.

### Phase 1 — Bounded inventory pre-pass

Classify files as:

- `known-workflow`
- `candidate-workflow`
- `orphan`
- `unknown`
- `ruled-out`

Track naming references to both `MoneyBall` and `MiroFish` wherever they affect contracts, state paths, generated artifacts, or documentation.

### Phase 2 — Workflow-first contract trace

Trace each primary workflow from producer to consumer:

- UI entry point;
- local state/store/context;
- API/client/service boundary;
- backend/service handler;
- persistence/read-write layer;
- generated artifacts;
- downstream display/report consumption.

For the LLM Wiki replacement, the important workflows are:

- upload/pending upload;
- ontology/project generation;
- graph build;
- simulation create/prepare/start;
- report generation and chat/query;
- graph data visualization.

### Phase 3 — Payload-level contract matrix

For each contract, record:

| Field | Meaning |
|---|---|
| `contract_id` | Stable identifier, e.g. `graph.data.response` |
| `workflow` | Owning workflow |
| `producer_file` / `producer_symbol` | Creator/mutator |
| `consumer_file` / `consumer_symbol` | Reader/display/transformer |
| `transport_or_storage` | Props, state, API, file, JSON, CSV, etc. |
| `payload_shape` | Object/file shape |
| `status_or_enum_values` | Lifecycle values |
| `persistence_key_or_path` | Storage key/path |
| `validation_or_normalization` | Validation/defaulting evidence |
| `mismatch_risk` | None/low/medium/high |
| `confidence` | `confirmed`/`likely`/`unknown`/`ruled out` |
| `evidence_refs` | File:line or file/symbol references |

### Phase 4 — Async lifecycle/status table

Record trigger, async boundary, initial/pending/success/failure states, retry/cancel behavior, progress reporting, persistence behavior, and negative paths.

### Phase 5 — Orphan and unknown reconciliation

Reconcile inventory with workflow traces so no relevant file is silently ignored.

### Phase 6 — Negative-path static review

Check missing-data, invalid-payload, failed-task, stale-task, missing-backend, and empty-output paths.

### Phase 7 — Final synthesis and risk ranking

Rank findings by user impact, implementation risk, and confidence.

## LLM Wiki replacement-specific analysis targets

| Target | Why it matters |
|---|---|
| `backend/app/api/graph.py` | Step 2/3 API behavior and task lifecycle |
| `backend/app/models/project.py` | Project metadata migration and status values |
| `backend/app/services/graph_builder.py` | Current Zep graph contract to preserve/adapt |
| `backend/app/services/zep_entity_reader.py` | Simulation entity read contract |
| `backend/app/services/zep_tools.py` | Report/search tool contract |
| `backend/app/services/simulation_manager.py` | Downstream profile generation from graph entities |
| `backend/app/services/report_agent.py` | Report/query behavior and graph search assumptions |
| `frontend/src/api/graph.js` | Frontend API contract |
| `frontend/src/views/MainView.vue` / `Process.vue` | Automatic step chaining and status/progress UI |
| `docs/analysis/workflow-stage-guide-moneyball-20260510.md` | Current workflow explanation to update |
