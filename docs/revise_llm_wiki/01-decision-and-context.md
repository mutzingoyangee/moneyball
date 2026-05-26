# 01. Decision and Context

## Decision

Replace Zep as the default storage/extraction backend for MoneyBall workflow step 3. Use an LLM Wiki as the primary project knowledge store and generate a local graph projection from wiki pages. Zep remains available only as an optional provider/export path until all legacy dependencies are removed or intentionally retained.

## Current MoneyBall workflow

The current documented and implemented flow is:

```text
1. Upload documents + simulation requirement
2. Generate ontology / project
3. Build Zep graph
4. Create / prepare / run simulation
5. Generate report + interaction
```

Important current implementation anchors:

| Area | Current evidence |
|---|---|
| Step 2 API | `backend/app/api/graph.py::generate_ontology` |
| Step 2 behavior | Creates project, stores uploaded files, extracts text, calls `OntologyGenerator.generate`, saves `project.ontology` and `analysis_summary`, sets status `ontology_generated` |
| Step 3 API | `backend/app/api/graph.py::build_graph` |
| Step 3 behavior | Requires `ZEP_API_KEY`, chunks extracted text, creates Zep graph, sets ontology, adds text batches, waits for Zep processing, saves `graph_id`, sets status `graph_completed` |
| Frontend callers | `frontend/src/views/MainView.vue`, `frontend/src/views/Process.vue`, `frontend/src/api/graph.js` |
| Downstream dependencies | `ZepEntityReader`, `ZepToolsService`, `simulation_manager.py`, `report_agent.py` expect Zep-like graph behavior |

## External references considered

| Reference | Relevant lesson for MoneyBall |
|---|---|
| Karpathy LLM Wiki gist | Raw sources remain immutable; LLM compiles knowledge into maintained markdown pages; wiki is a durable reasoning artifact, not temporary retrieval context |
| `atomicstrata/llm-wiki-compiler` | Incremental source hashing, concept/page generation, wikilink resolution, schema kinds, review queues, lint, and graph exports are practical compiler features |
| `skyllwt/OmegaWiki` | Wiki-centric lifecycle: typed entities/relationships, graph visualization, all skills read/write wiki, explicit gaps, anti-repetition memory |
| `Lum1104/Understand-Anything` | A Karpathy-pattern wiki can be parsed into an explorable graph using deterministic `index.md`/wikilink/category parsing plus LLM-discovered entities, claims, and implicit relationships |
| `AgriciDaniel/claude-obsidian` | A production wiki needs `index.md`, `log.md`, `hot.md`, entity/concept/source pages, contradiction flags, linting, and citation-backed answers |
| `sdyckjq-lab/llm-wiki-skill` | Implementation-grade patterns: `raw/`, `wiki/`, `purpose.md`, `.wiki-schema.md`, `.wiki-cache.json`, confidence labels, SHA256 dedup, two-step ingest, validation, health checks, graph export |

## Why replace Zep by default

1. **LLM Wiki is a better source of truth for MoneyBall's planning/simulation domain.** It preserves source evidence, claims, contradictions, confidence, and durable summaries in human-readable files.
2. **Zep is currently opaque and service-dependent.** It requires `ZEP_API_KEY` and pushes extraction/storage into an external graph backend.
3. **The added references make local graph projection credible.** The graph can be derived from markdown frontmatter, wikilinks, index categories, relationship vocabulary, and optional LLM-discovered implicit edges.
4. **Downstream graph consumers can be preserved through an adapter.** MoneyBall can keep the current node/edge response shape while changing the storage backend.

## Alternatives considered

| Option | Verdict | Reason |
|---|---|---|
| Keep Zep primary and add wiki as documentation | Rejected | Keeps opaque external graph as source of truth and weakens compounding wiki value |
| Hard-delete Zep immediately | Rejected | Simulation/report paths still instantiate Zep-specific readers/tools |
| Require Obsidian at runtime | Rejected | MoneyBall should output Obsidian-compatible markdown but not depend on Obsidian or plugins |
| Hybrid provider migration, wiki default | Selected | Enables safe migration while making LLM Wiki the primary long-term backend |

## Final target flow

```text
1. Upload documents + simulation requirement
2. Compile Project Wiki
3. Build Wiki Graph
4. Create / prepare / run simulation from provider graph
5. Generate report + interaction with wiki citations
```
