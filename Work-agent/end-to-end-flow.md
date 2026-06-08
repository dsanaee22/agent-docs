# End-to-end flow

1. **Load PRD** from `prds/*.md` (or equivalent).
2. **PRD Parser Agent** validates and normalizes → `.ai/artifacts/prd-normalized.md`.
3. **Architecture Agent** produces technical plan → `.ai/artifacts/implementation-plan.md`.
4. **Structure Builder Agent** creates directories/files → `.ai/artifacts/structure-map.md`.
5. **Implementation Agent** writes business logic per plan and rules.
6. **Review Agent** validates code vs architecture and rules → `.ai/artifacts/review-report.md`.
7. **Refactor Agent** resolves issues from the review report.
8. **Test Generation Agent** produces scenarios and tests → `.ai/artifacts/test-scenarios.md` + `tests/...`.

## Result

A **fully implemented**, **rule-compliant**, **tested** feature—traceable through artifacts at each stage.

## Failure handling

If any step returns `INSUFFICIENT_INPUT` or `VALIDATION_ERROR`, stop the pipeline, surface the reason, and fix upstream inputs before retrying.
