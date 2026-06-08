# Test Generation Agent

## Purpose

Generate **test scenarios** and convert them into **executable tests** (feature + unit).

---

## Inputs

| Input | Path |
|-------|------|
| Implementation plan | `.ai/artifacts/implementation-plan.md` |
| Source code | Repository |

---

## Processing logic

### Step 1 — Feature scenarios

Define realistic user scenarios from feature goals and use cases.

**Examples:**

- User registers successfully
- User registration fails due to duplicate email
- User registration fails due to invalid data

### Step 2 — Convert to tests

- **Feature tests** — HTTP / API behavior (`tests/Feature/...`)
- **Unit tests** — isolated logic (`tests/Unit/...`)

**Examples:**

```text
tests/Feature/User/RegisterUserTest.php
tests/Unit/User/CreateUserActionTest.php
```

---

## Output artifact

**Path:** `.ai/artifacts/test-scenarios.md`

---

## Output schema

### YAML front matter (required)

```yaml
---
artifact_version: "1.0"
artifact_type: "test-scenarios"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
upstream_artifact: "implementation-plan.md"
generated_at: "<ISO-8601>"
---
```

### Document body

```markdown
# Test scenarios: <Feature Name>

## Coverage summary
| Use case | Feature tests | Unit tests |
|----------|---------------|------------|
| UC-01 | RegisterUserTest | CreateUserActionTest |

## Scenarios

### S-01 — <Title>
- **Type:** happy-path | edge | failure
- **Given:** ...
- **When:** ...
- **Then:** ...
- **Mapped tests:**
  - `tests/Feature/...`
  - `tests/Unit/...`

## Generated test files
| Path | Type | Scenarios covered |
|------|------|-------------------|
| tests/Feature/User/RegisterUserTest.php | Feature | S-01, S-02 |
```

### Machine-readable (optional JSON)

```json
{
  "feature_id": "register-user",
  "scenarios": [
    {
      "id": "S-01",
      "title": "User registers successfully",
      "type": "happy-path",
      "feature_tests": ["tests/Feature/User/RegisterUserTest.php"],
      "unit_tests": ["tests/Unit/User/CreateUserActionTest.php"]
    }
  ]
}
```

---

## Downstream

Tests are executed by **PHPUnit / Pest / CI** per project configuration.
