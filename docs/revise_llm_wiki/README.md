# MoneyBall LLM Wiki Revision Plan

This folder consolidates the planning documents for replacing MoneyBall's current Zep-backed workflow steps 2-3 with an LLM Wiki-first knowledge pipeline.

## Final document set

| File | Purpose |
|---|---|
| `01-decision-and-context.md` | Final decision, current MoneyBall state, external references, and alternatives considered |
| `02-product-requirements.md` | Consolidated PRD for the LLM Wiki replacement |
| `03-migration-plan.md` | Implementation phases, code touchpoints, and rollout strategy |
| `04-test-and-verification.md` | Consolidated unit/API/integration/manual verification plan |
| `05-source-analysis-strategy.md` | Read-only source-analysis strategy that informed the workflow mapping |
| `_archive/` | Original fragmented/iterative plan files preserved for traceability |

## Final decision

Replace Zep as the **default** step-3 knowledge backend. Make LLM Wiki the primary project knowledge store, derive a local graph JSON projection from it, and keep Zep only as an optional legacy/export provider during migration.

```text
Current:
Documents -> ontology -> Zep graph -> simulation/report

Target:
Documents -> project LLM Wiki -> local wiki graph -> simulation/report
```

## Why the files were consolidated

The previous folder mixed initial PRD/test-spec drafts, revised PRD/test-spec drafts, and a broader source-analysis strategy. The revised drafts superseded much of the initial content, but the initial files contained useful compatibility and acceptance details. This folder now keeps one canonical document per topic and archives the old fragments.
