# 02. Product Requirements

## Objective

Replace MoneyBall's current ontology-generation plus Zep graph-build workflow with a wiki-first knowledge compilation pipeline inspired by Karpathy's LLM Wiki pattern, while keeping simulation/report stages stable through a local graph contract adapter.

## Product behavior

1. User uploads documents and enters the simulation requirement as today.
2. Backend creates a project and stores immutable source artifacts.
3. Step 2 becomes **Compile Project Wiki**:
   - uses the simulation requirement as `purpose.md` / ingestion objective;
   - runs structured analysis before page generation;
   - validates analysis schema;
   - generates or updates markdown wiki pages;
   - updates `index.md`, `log.md`, `hot.md`, and `.wiki-cache.json`.
4. Step 3 becomes **Build Wiki Graph**:
   - parses wiki frontmatter, wikilinks, index categories, and relationship vocabulary;
   - optionally runs LLM relationship extraction for implicit edges and claims;
   - writes `knowledge-graph.json` under the project directory;
   - exposes graph data through the existing `/api/graph/data/:graphId` response shape.
5. Simulation and report stages consume a graph-provider interface, not concrete Zep classes.

## Required project layout

Within each MoneyBall project directory:

```text
files/                         # existing uploaded/original source storage
raw/                           # optional immutable normalized raw source mirror
extracted_text.txt             # existing extracted text artifact
purpose.md                     # simulation requirement + analysis objective
.wiki-schema.md                # page contracts, confidence policy, graph vocabulary
.wiki-cache.json               # source hash -> generated pages / graph ids
knowledge-graph.json           # local graph projection
wiki/
  index.md                     # master catalog
  log.md                       # append-only operation log
  hot.md                       # compact recent/project context cache
  overview.md                  # executive summary
  sources/                     # source summary pages
  entities/                    # person/org/place/concept/entity pages
  topics/                      # themes/events/issues
  claims/                      # optional claim/evidence pages
  synthesis/                   # reports/queries saved back to wiki
  queries/                     # persisted useful answers
```

## Functional requirements

- New projects must complete steps 2-3 without `ZEP_API_KEY`.
- Existing upload/project creation behavior should remain stable unless an explicit versioned endpoint is introduced.
- Raw inputs and extracted text must be preserved per project.
- Wiki pages must include source attribution, provenance, confidence, and useful wikilinks.
- `index.md` and append-only `log.md` must be maintained.
- `hot.md` should summarize recent/project-critical context for fast report/query grounding.
- `.wiki-cache.json` must support SHA256 source deduplication and changed-source rebuilds.
- The wiki graph projector must create stable node/edge IDs and a shareable JSON artifact.
- `GET /api/graph/data/:graphId` must keep the current frontend-compatible graph shape.
- Simulation preparation must read entities from the local wiki graph.
- Report/query tools must cite wiki pages/sources and avoid Zep calls on wiki-backed projects.
- Health/lint checks must detect orphans, dead links, missing provenance, invalid confidence labels, and graph referential integrity errors.

## Confidence and provenance model

Use explicit confidence labels in analysis JSON, page frontmatter, claims, and graph attributes:

| Label | Meaning |
|---|---|
| `EXTRACTED` | Directly present in source text; should include source quote/evidence |
| `INFERRED` | Derived from one or more source facts; should include reasoning basis |
| `AMBIGUOUS` | Source is unclear, conflicting, or underspecified |
| `UNVERIFIED` | Useful but not supported by the provided source; should be minimized and clearly flagged |

## Graph contract

Graph projection must remain compatible with current UI/downstream services.

### Graph ID

```text
wiki_<project_id>
```

### Node fields

```text
uuid
name
labels
summary
attributes
created_at
```

Recommended node attributes:

```text
wiki_path
confidence
provenance
source_quotes
raw_source_ids
updated_at
page_type
```

### Edge fields

```text
uuid
name
fact
fact_type
source_node_uuid
target_node_uuid
source_node_name
target_node_name
attributes
episodes / evidence
```

Recommended edge attributes:

```text
wiki_path
confidence
provenance
source_quotes
raw_source_ids
relationship_type
updated_at
```

## Non-goals for the first implementation

- Perfect semantic equivalence with Zep extraction.
- Rebuilding every report-agent tool in one pass.
- Requiring Obsidian, Obsidian plugins, or MCP in the server runtime.
- A large UI redesign beyond labels, progress, provenance, and graph display compatibility.
- Removing all Zep code before legacy projects and downstream tools are migrated.

## Acceptance criteria

- A new project can be created from uploaded docs without `ZEP_API_KEY`.
- The project directory contains source artifacts, compiled wiki files, cache, and `knowledge-graph.json`.
- The UI progresses through wiki compilation and graph projection and displays nodes/edges.
- Simulation preparation generates profiles from wiki graph entities.
- Report/query tools cite wiki pages/sources and do not call Zep for wiki-backed projects.
- Legacy Zep projects can still load while migration support remains.
