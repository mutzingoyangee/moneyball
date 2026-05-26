# 03. Migration Plan

## Strategy

Use a provider-based migration. Make the LLM Wiki backend the new default path, but first isolate current Zep dependencies behind a provider interface so downstream simulation/report code can be converted safely.

## Phase 0 — Compatibility seam

### Goal

Stop the rest of the app from depending directly on Zep classes.

### Work

- Add a graph-provider abstraction, e.g. `KnowledgeGraphProvider` or `GraphProvider`.
- Wrap the existing Zep implementation behind `ZepGraphProvider`.
- Add a skeletal `WikiGraphProvider` that can return local graph JSON once generated.
- Extend project metadata with:
  - `knowledge_backend`
  - `graph_backend`
  - `wiki_id`
  - `wiki_path`
  - `wiki_compile_task_id`
  - `wiki_graph_task_id`

### Likely files

- `backend/app/models/project.py`
- `backend/app/services/zep_entity_reader.py`
- `backend/app/services/zep_tools.py`
- `backend/app/services/simulation_manager.py`
- `backend/app/services/report_agent.py`

## Phase 1 — Wiki compiler MVP

### Goal

Generate a durable, local project wiki from uploaded documents and the simulation requirement.

### Work

- Add `backend/app/services/wiki_compiler.py`.
- Use a two-step LLM flow:
  1. structured analysis JSON: `entities`, `topics`, `connections`, `claims`, `contradictions`, `new_vs_existing`;
  2. markdown page generation from validated analysis JSON.
- Validate required fields before writing pages.
- Write `purpose.md`, `.wiki-schema.md`, `.wiki-cache.json`, `wiki/index.md`, `wiki/log.md`, `wiki/hot.md`, `wiki/overview.md`, and page folders.
- Reuse existing extracted text and file storage where possible.

### Notes

This phase replaces the product meaning of “generate ontology” with “compile project wiki”, but the endpoint may remain stable during migration.

## Phase 2 — Wiki graph projection

### Goal

Generate a local graph from wiki pages that satisfies the current MoneyBall graph contract.

### Work

- Add `backend/app/services/wiki_graph.py`.
- Parse frontmatter, `[[wikilinks]]`, index sections, relationship vocabulary, and claim/evidence pages.
- Optionally run an LLM pass for implicit edges and claims.
- Write `knowledge-graph.json`.
- Return `graph_id = wiki_<project_id>`.
- Keep `/api/graph/data/:graphId` frontend-compatible.

## Phase 3 — API adaptation

### Goal

Preserve the user-facing flow while changing the backend implementation.

### Work

- Update `backend/app/api/graph.py` so:
  - project creation compiles wiki by default;
  - graph build creates wiki graph by default;
  - legacy Zep behavior is explicit via `knowledge_backend=zep` or config.
- Keep task polling semantics for compile/build progress.
- Return clear errors for malformed sources, failed wiki generation, failed graph projection, and empty graph output.

## Phase 4 — Downstream conversion

### Goal

Make simulation and report stages consume the provider API.

### Work

- Change simulation entity reads from `ZepEntityReader` to provider methods.
- Change report/search tools from `ZepToolsService` to provider/wiki query methods.
- Support wiki citations, confidence labels, and source evidence in report answers.
- Ensure wiki-backed projects do not instantiate Zep clients.

## Phase 5 — Frontend and docs cleanup

### Goal

Make the UX match the new mental model.

### Work

- Rename visible stages:
  - Step 2: `Compile Project Wiki`
  - Step 3: `Build Wiki Graph`
- Surface provenance/confidence/contradiction/gap indicators where useful.
- Add graph health/lint status.
- Update workflow documentation in `docs/analysis/` or successor docs.

## Main code touchpoints

| Area | Files |
|---|---|
| Backend API | `backend/app/api/graph.py` |
| Project metadata | `backend/app/models/project.py` |
| Current ontology/Zep services | `backend/app/services/ontology_generator.py`, `backend/app/services/graph_builder.py` |
| New wiki services | `backend/app/services/wiki_compiler.py`, `backend/app/services/wiki_graph.py` |
| Downstream simulation | `backend/app/services/simulation_manager.py`, `backend/app/services/zep_entity_reader.py` |
| Downstream report/search | `backend/app/services/zep_tools.py`, `backend/app/services/report_agent.py` |
| Frontend API/view | `frontend/src/api/graph.js`, `frontend/src/views/MainView.vue`, `frontend/src/views/Process.vue` |
| Documentation | `docs/analysis/workflow-stage-guide-moneyball-20260510.md`, `docs/revise_llm_wiki/` |

## Rollback strategy

- Keep `ZepGraphProvider` available while `WikiGraphProvider` matures.
- Project metadata should explicitly record backend type so legacy projects continue to route to Zep.
- If wiki graph projection fails, project status should fail with actionable error details instead of silently falling back to Zep.
