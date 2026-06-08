# Artifact system

Agents communicate using **standardized artifacts** stored in:

```text
.ai/artifacts/
```

This directory is the **only** canonical location for pipeline artifacts (repository root → `.ai` → `artifacts`). Do **not** use a top-level `artifacts/` folder at the project root; paths in agent docs always mean **`.ai/artifacts/<filename>`**.

References in YAML front matter (for example `upstream_artifact`) use the **filename** (for example `prd-normalized.md`) and are always resolved relative to **`.ai/artifacts/`**.

Artifacts must follow **strict schemas** so agents can reliably parse them.

---

## Allowed artifacts

| File | Produced by | Consumed by |
|------|-------------|-------------|
| `prd-normalized.md` | PRD Parser Agent | Architecture Agent |
| `implementation-plan.md` | Architecture Agent | Structure Builder, Implementation, Test Generation |
| `structure-map.md` | Structure Builder Agent | Implementation, Review (optional) |
| `review-report.md` | Review Agent | Refactor Agent |
| `test-scenarios.md` | Test Generation Agent | Humans / CI / test runners |

---

## Shared front matter (recommended)

Each artifact may start with YAML front matter for machine parsing:

```yaml
---
artifact_version: "1.0"
feature_id: "register-user"
feature_name: "User Registration"
generated_at: "2026-03-29T12:00:00Z"
upstream_artifact: "prd-normalized.md"
pipeline_state: "SUCCESS"
---
```

---

## Schema: `prd-normalized.md`

**Twelve sections (§1–§12)** per the Feature Documentation Template / [Target document shape](./agents/01-prd-parser-agent.md#target-document-shape-normalized-output), populated per the PRD Parser agent—not a thin reformat. See [agents/01-prd-parser-agent.md](./agents/01-prd-parser-agent.md).

---

## Schema: `implementation-plan.md`

See [agents/02-architecture-agent.md](./agents/02-architecture-agent.md) for the full schema.

---

## Schema: `structure-map.md`

See [agents/03-structure-builder-agent.md](./agents/03-structure-builder-agent.md) for the full schema.

---

## Schema: `review-report.md`

See [agents/05-review-agent.md](./agents/05-review-agent.md) for the full schema.

---

## Schema: `test-scenarios.md`

See [agents/07-test-generation-agent.md](./agents/07-test-generation-agent.md) for the full schema.

---

## Validation rules

1. Filenames must match exactly (case-sensitive on Linux CI).
2. Body content must match the **output schema** of the producing agent.
3. If `pipeline_state` is not `SUCCESS`, downstream agents must not proceed without human override.
