# Agent output states

Each agent must produce one of the following **terminal states** for a pipeline step.

| State | Meaning |
|-------|---------|
| `SUCCESS` | Artifact generated successfully (or code/refactor completed as specified). |
| `INSUFFICIENT_INPUT` | Required information missing; pipeline must stop or request clarification. |
| `VALIDATION_ERROR` | Input artifact schema invalid or failed validation rules. |

---

## Usage

- Downstream agents **must not** run on `INSUFFICIENT_INPUT` or `VALIDATION_ERROR` unless a human explicitly overrides.
- Artifacts should record state in front matter:

```yaml
---
pipeline_state: "SUCCESS"
# or
pipeline_state: "INSUFFICIENT_INPUT"
failure_reason: "Missing Functional Requirements section in PRD"
---
```

---

## Mapping to agents

| Agent | Typical SUCCESS output |
|-------|-------------------------|
| PRD Parser | Valid `prd-normalized.md` |
| Architecture | Valid `implementation-plan.md` |
| Structure Builder | Valid `structure-map.md` |
| Implementation | Code committed to structure |
| Review | Valid `review-report.md` (may list issues) |
| Refactor | Code aligned with review fixes |
| Test Generation | Valid `test-scenarios.md` + test files |

`Review Agent` may still return `SUCCESS` while reporting issues in the report body; the **presence of blocking issues** should be indicated inside `review-report.md` (see schema).
