# Review Agent

## Purpose

Ensure generated code follows **architecture rules** and **coding standards**.

---

## Inputs

| Input | Path |
|-------|------|
| Generated source code | Repository |
| Coding rules | `docs/c-rules/` |
| Architecture rules | `docs/b-architecture/` |

---

## Checklist

### Architecture

- Layer boundaries respected
- No controller → repository **direct** calls (service orchestration)
- Service orchestration correct

### Naming

- Naming conventions followed

### Validation

- Input validation present where required
- DTO usage correct

### Security

- Authorization checks where required

### Code quality

- Single responsibility
- No oversized classes

---

## Output artifact

**Path:** `.ai/artifacts/review-report.md`

---

## Output schema

### YAML front matter (required)

```yaml
---
artifact_version: "1.0"
artifact_type: "review-report"
feature_id: "<slug>"
pipeline_state: "SUCCESS"        # SUCCESS even if issues listed
blocking_issues_count: 0         # >0 means Refactor must run before merge
non_blocking_issues_count: 0
generated_at: "<ISO-8601>"
---
```

### Document body

```markdown
# Review report: <Feature Name>

## Summary
- **Verdict:** PASS | PASS_WITH_ISSUES | FAIL
- **Blocking issues:** n
- **Non-blocking issues:** m

## Issues found

### Architecture issues
| ID | Severity | File | Description | Rule reference |
|----|----------|------|-------------|----------------|
| A-01 | blocking | ... | Controller calls repository | b-architecture / c-rules |

### Rule violations
| ID | Severity | File | Description | Rule reference |
|----|----------|------|-------------|----------------|

### Security risks
| ID | Severity | File | Description |
|----|----------|------|-------------|

### Missing validations
| ID | Severity | File | Description |
|----|----------|------|-------------|

## Recommended fixes
| Issue ID | Suggested change |
|----------|------------------|
| A-01 | Inject service; delegate to action |
```

### Severity levels

| Severity | Meaning |
|----------|---------|
| `blocking` | Must fix before merge / next pipeline step |
| `non-blocking` | Should fix; may proceed with caution |

---

## Downstream consumer

**Refactor Agent** — applies fixes per this report.
