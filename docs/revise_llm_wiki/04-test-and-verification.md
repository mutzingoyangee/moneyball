# 04. Test and Verification Plan

## Unit tests

- `Project.from_dict` loads legacy projects without wiki fields and new projects with wiki metadata.
- Wiki analysis schema validation accepts valid `entities/topics/connections/claims` JSON.
- Wiki analysis schema validation rejects missing confidence/provenance where required.
- Cache tests verify unchanged source hash skips LLM regeneration.
- Cache tests verify changed source hash triggers update.
- Wiki page writer creates/updates:
  - `index.md`
  - `log.md`
  - `hot.md`
  - source pages
  - entity pages
  - topic pages
  - claim/evidence pages where enabled
- Wiki graph projector parses:
  - frontmatter
  - `[[wikilinks]]`
  - relationship vocabulary
  - claim/evidence metadata
- Wiki graph projector creates stable node/edge IDs.
- Graph provider interface returns equivalent shapes for wiki and legacy Zep implementations:
  - `get_graph_data`
  - entity filtering
  - search/query where supported.

## API tests

- New default step 2-3 path works with no `ZEP_API_KEY`.
- `/api/graph/ontology/generate` or successor endpoint creates project wiki artifacts.
- `/api/graph/build` or successor endpoint writes `knowledge-graph.json` and returns `wiki_<project_id>`.
- `/api/graph/data/:graphId` returns current frontend-compatible graph shape.
- Legacy Zep path still works only when explicitly configured and API key exists.
- Error responses are clear for:
  - malformed source input;
  - empty wiki output;
  - invalid analysis JSON;
  - graph projection failure;
  - missing project;
  - unsupported backend.

## Integration tests

- Upload fixture PDF/TXT/MD -> compile wiki -> build graph -> prepare simulation -> generate minimal report.
- Simulation preparation generates profiles from wiki graph entities.
- Report answers include wiki/source citations and confidence labels.
- Graph lint fails on orphan node references and passes after repair.
- Frontend build passes after renamed stages and graph API compatibility changes.

## Regression tests

- Existing legacy Zep project JSON loads successfully.
- Existing frontend workflow can still reach graph display using the same graph data schema.
- Existing simulation/report routes do not import or instantiate Zep classes for wiki-backed projects.
- Existing graph visualization handles `wiki_<project_id>` graph IDs.

## Manual validation

- Run a small Korean/English mixed document through the workflow.
- Inspect generated wiki in Obsidian or a plain editor.
- Confirm source quotes and page language remain readable for Korean/Chinese/English mixed sources.
- Verify graph visualization is useful for teaching/exploration, not only visually dense.
- Verify graph does not contain only orphan nodes unless the source genuinely lacks relationships.
- Confirm report/query answers cite wiki pages and source evidence rather than unstated model memory.

## Completion evidence required before claiming implementation done

- Passing targeted backend unit/API tests.
- Passing frontend build or targeted frontend checks.
- A generated project wiki sample with `index.md`, `log.md`, `.wiki-cache.json`, and `knowledge-graph.json`.
- A graph API response sample proving the existing node/edge contract is preserved.
- A simulation preparation smoke result using wiki graph entities.
