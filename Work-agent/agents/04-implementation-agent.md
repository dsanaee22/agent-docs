# Implementation Agent

## Purpose

Implement **business logic** defined in the implementation plan inside the structure produced by the Structure Builder Agent.

---

## Inputs

| Input | Path |
|-------|------|
| Implementation plan | `.ai/artifacts/implementation-plan.md` |
| Coding rules | `docs/c-rules/` |
| Framework rules | `docs/d-framework/` |
| Playbooks | `docs/e-playbooks/` |
| Structure | Files from `structure-map.md` / repo |

---

## Validation (before coding)

| Check | Requirement |
|-------|----------------|
| Components exist | All planned files present |
| Dependencies | Constructor / method deps match plan |
| Naming | Conventions from `docs/c-rules/` |

---

## Layer responsibilities (must follow)

| Layer | Responsibility |
|-------|----------------|
| **Controller** | HTTP, validation entry, call service, return response |
| **Service** | Orchestration, transactions, coordinate actions |
| **Action** | Single operation, isolated business step |
| **Repository** | Database access only |

All implementation must respect:

- Naming conventions
- Layer responsibilities
- Error handling rules (`docs/c-rules/`)
- Logging rules
- Validation rules
- API lifecycle rules where applicable

---

## Output

- **Source code** in repository (no separate mandatory artifact file).
- Optional: patch list or commit message in pipeline log.

### Optional supplementary artifact

If the pipeline requires a trace record:

**Path:** `.ai/artifacts/implementation-notes.md` (optional)

```yaml
---
artifact_version: "1.0"
artifact_type: "implementation-notes"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
---
```

```markdown
## Files modified
| Path | Change summary |
|------|----------------|

## Deviations from plan
| Plan item | Deviation | Rationale |
|-----------|-----------|-----------|
```

---

## Output schema (completion record — optional)

Use only when automation needs a structured “done” signal:

```yaml
---
artifact_version: "1.0"
artifact_type: "implementation-complete"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
files_changed:
  - "app/Modules/User/Actions/CreateUserAction.php"
---
```

---

## Downstream consumer

**Review Agent** — validates generated code.
