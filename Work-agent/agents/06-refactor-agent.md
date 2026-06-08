# Refactor Agent

## Purpose

Resolve issues identified by the **Review Agent** without introducing **new** architecture or rule violations.

---

## Inputs

| Input | Path |
|-------|------|
| Review report | `.ai/artifacts/review-report.md` |
| Generated source code | Repository |

---

## Processing logic

For each issue in the review report:

1. **Identify** affected files.
2. **Apply** refactoring (minimal change that fixes the issue).
3. **Re-validate** against `docs/b-architecture/` and `docs/c-rules/`.

The agent **must not**:

- Introduce new architecture violations
- Bypass layer rules for convenience
- Add unrelated features

---

## Output

- **Refactored source code** in repository.
- Optional: update `review-report.md` or emit a short **refactor log**.

### Optional artifact

**Path:** `.ai/artifacts/refactor-log.md`

```yaml
---
artifact_version: "1.0"
artifact_type: "refactor-log"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
upstream_artifact: "review-report.md"
---
```

```markdown
## Resolved issues
| Review issue ID | File | Resolution |
|-----------------|------|--------------|

## Remaining issues
| Review issue ID | Reason |
|-----------------|--------|
```

---

## Output schema (refactor completion — optional)

```yaml
---
artifact_version: "1.0"
artifact_type: "refactor-complete"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
resolved_issue_ids: ["A-01", "R-02"]
remaining_blocking_ids: []
---
```

---

## Downstream consumer

**Test Generation Agent** — runs on stable, refactored code.
