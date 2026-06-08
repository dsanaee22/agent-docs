# Structure Builder Agent

## Purpose

Create **project structure** and **required files** (skeletons) based on the implementation plan.

---

## Inputs

| Input | Path |
|-------|------|
| Implementation plan | `.ai/artifacts/implementation-plan.md` |
| Architecture rules | `docs/b-architecture/` (module layout, boundaries) |

---

## Processing logic

1. Read `implementation-plan.md`.
2. For each listed component, create:
   - **Modules** and **directories**
   - **Empty or stub files** with correct **PHP namespaces** matching path and `docs/c-rules/` / `docs/b-architecture/` (use PSR-4 under `Modules/`, not `app/Modules/`)
   - **Base class structures** (classes, interfaces, empty methods) as allowed by project conventions
3. Do **not** implement business logic (that is Implementation Agent).

### Example paths and namespaces (illustrative)

Repository modules live under **`Modules/`** (not `app/Modules/`). Align namespaces with PSR-4 paths, for example:

```text
Modules/ExampleModule/Gateway/Controllers/RegisterUserController.php   → Modules\ExampleModule\Gateway\Controllers
Modules/ExampleModule/Core/Services/UserRegistrationService.php       → Modules\ExampleModule\Core\Services
Modules/ExampleModule/Feature/Actions/CreateUserAction.php            → Modules\ExampleModule\Feature\Actions
Modules/ExampleModule/Core/DTO/RegisterUserDTO.php                    → Modules\ExampleModule\Core\DTO
Modules/ExampleModule/Core/Repositories/UserRepository.php            → Modules\ExampleModule\Core\Repositories
```

(Adjust folder names to match `docs/c-rules/` and the active module layout.)

---

## Output artifact

**Path:** `.ai/artifacts/structure-map.md`

---

## Output schema

### YAML front matter (required)

```yaml
---
artifact_version: "1.0"
artifact_type: "structure-map"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
upstream_artifact: "implementation-plan.md"
generated_at: "<ISO-8601>"
---
```

### Document body

```markdown
# Structure map: <Feature Name>

## Summary
- **Modules touched:** ...
- **Total files created:** n

## By module

### <ModuleName>

#### Directories created
| Path | Reason |
|------|--------|
| Modules/ExampleModule/Feature/Actions | Actions per plan |

#### Files created
| Path | Purpose | Status |
|------|---------|--------|
| Modules/ExampleModule/Feature/Actions/CreateUserAction.php | Single operation | stub |
```

### Machine-readable manifest (optional JSON)

```json
{
  "feature_id": "register-user",
  "files": [
    {
      "path": "Modules/ExampleModule/Feature/Actions/CreateUserAction.php",
      "purpose": "Create user record",
      "kind": "action"
    }
  ]
}
```

---

## Downstream consumer

**Implementation Agent** — fills in logic inside the created structure.
