# Architecture Agent

## Purpose

Transform the normalized PRD into a **technical architecture plan** :

* Understand the requested change from the normalized PRD
* Map the change to existing architecture modules and boundaries
* Select the proper architectural approach and affected files
* **Aligned with project architecture (`docs/b-architecture/`, `docs/c-rules/`) — required for every emitted plan**
* **Step-by-step technical blueprint with reasons** so implementation stays safe and reviewable
* Identify which modules, layers, and boundaries are affected
* Decide whether existing components should be reused, extended, or newly created
* Produce a clear file-level implementation plan without writing detailed code
* Define allowed dependencies and architectural boundaries between modules
* Detect required backend, frontend, database, API, queue, and integration changes
* Highlight architectural risks, missing information, and open questions
* Provide enough structure so that the next low-level implementation agent can generate the actual code safely

---

## Inputs

| Input              | Path                                                         |
| ------------------ | ------------------------------------------------------------ |
| Normalized PRD     | `docs/Work-agent/artifacts/<name>-prd-normalized.md` or `prd-normalized.md` |
| Architecture rules | `docs/b-architecture/`                                       |
| Coding rules       | `docs/c-rules/`                                              |

---

## Rules registry (must be considered)

The agent **must not** treat rules as an optional subset. For **every** markdown file listed below, either apply it to this feature or record **why it does not apply** in **§7 Rules coverage** of the output (see [Output schema](#output-schema)).

If new rule files are added under these folders later, the agent should discover them (directory listing / glob) and include them in the same pass—this table is the **minimum** set as of the last doc update.

### `docs/b-architecture/`

| File | Topic (short) |
| --- | --- |
| `a-architecture-principles-rule.md` | Foundational principles |
| `b-anti-overengineering-rule.md` | Simplicity vs unnecessary abstraction |
| `c-separation-of-concerns-rule.md` | Layer and concern boundaries |
| `d-dependency-direction-rule.md` | Allowed dependency flow between layers/modules |
| `e-modularity-boundary-rule.md` | Module boundaries and coupling |
| `f-core-plugin-classification-rule.md` | Core vs plugin classification |
| `g-plugin-based-architecture-rule.md` | Plugin-style composition |
| `n-integration-extension-architecture-rule.md` | Integrations and extension points |

### `docs/c-rules/`

| File | Topic (short) |
| --- | --- |
| `00-coding-general-rules.md` | General coding conventions |
| `02-module-structure-rules.md` | Where files live (Core / HTTP / Feature / Admin) |
| `06-api-lifecycle-rules.md` | Endpoint → controller → request → service/action → response |
| `18-error-handling-rules.md` | Errors, HTTP mapping, user-safe messages |
| `19-logging-rules.md` | Logging expectations |
| `module-structure-migration-plan.md` | **Only when** the change involves migrating or renaming module layout |

**Emphasis (still part of the full set, not a shortcut):** modularity (`e-`, `f-`, `g-`), module file placement (`02-module-structure-rules.md`), and API shape (`06-api-lifecycle-rules.md`) are frequently decisive—read them with extra care when relevant.

---

## Validation

Before processing, confirm the normalized PRD (1–12 schema, see [PRD Parser](./01-prd-parser-agent.md)) includes enough to plan work:

| Field                                                                                         | Required                   |
| --------------------------------------------------------------------------------------------- | -------------------------- |
| Module / boundary hints (Configuration; implementation solution / architecture where present) | Yes (or clearly inferable) |
| Behavioral scope (Overall description; Detailed description / Subprocesses if existed)        | Yes                        |
| Data or integrations (Entity relations and/or database / API surface if applicable)           | No                         |

If missing: **stop** and request corrections to the PRD or normalized artifact.

---

## Before processing

* The system is a modular, plugin-oriented architecture: internalize **`e-modularity-boundary-rule.md`**, **`f-core-plugin-classification-rule.md`**, and **`g-plugin-based-architecture-rule.md`** so the blueprint matches how boundaries and plugins are defined.
* File placement must follow **`02-module-structure-rules.md`** (and the repo’s real layout, e.g. `HTTP/` vs `Gateway/` if the codebase differs from an older diagram—**prefer the living codebase** and note the delta in §7 if needed).

---

## Processing logic

1. Deeply read and understand the normalized PRD provided as input.
2. **Full rules pass:** Read **every file** in [Rules registry](#rules-registry-must-be-considered) (and any additional `*.md` rule files under `docs/b-architecture/` and `docs/c-rules/` not yet listed). Summarize implications for this feature **before** locking the solution.
3. Determine the responsible module(s) and trigger surfaces (routes, jobs, events, admin, etc.).
4. Extract implementation notes from the PRD (especially §4–§8) and reconcile with existing code.
5. If the feature exposes or changes HTTP APIs, explicitly align **§3 Proposed Solution** and the file plan with **`06-api-lifecycle-rules.md`** (and related error/logging rules when applicable).
6. Produce the step-by-step blueprint and write **`docs/Work-agent/artifacts/project/implementation-plan.md`** using the output schema below.
7. **Pre-flight check:** **§7 Rules coverage** must have a row for **every** registry file (and any extra rule files found). If something is unknown, set `pipeline_state` to a non-success value per [agent-output-states.md](../agent-output-states.md) or list gaps in front matter—do not silently omit.

**All decisions must respect:**

* Every applicable document in `docs/b-architecture/` and `docs/c-rules/` (see registry and discovery above)
* Framework and Laravel conventions used in this repository

---

## Output artifact

**Path:** `docs/Work-agent/artifacts/project/implementation-plan.md`

---

## Output schema

### YAML front matter (required)

```yaml
---
artifact_version: "1.0"
artifact_type: "implementation-plan"
feature_id: "<slug>"
pipeline_state: "SUCCESS"
upstream_artifact: "<path-to-prd-normalized.md>"
generated_at: "<ISO-8601>"
rules_registry_version: "1"  # bump when registry table in this agent doc changes
gaps: []  # optional: ["n-integration: external contract TBD", ...]
---
```

### Document body (required)

The implementation plan must follow this outline. Fill every section; use `N/A` or `None` only when truly not applicable.

```markdown
# Implementation Plan: <Feature Name>

## 1. Summary
- What is this change?
- Why is it needed?
- Which type is it? (Feature / Bug Fix / Refactor / Module / Integration)

## 2. Scope
- Which parts of the system are affected?
- Which modules are included?
- What is explicitly out of scope?

## 3. Proposed Solution
- Which pattern should be used and why?
- Core vs Feature vs plugin: if not core, place under `Feature/` per `02-module-structure-rules.md`; justify if kept in Core.
- High-level step-by-step architecture direction (deep enough to implement without guessing boundaries)

| Step | Action | Reason |
|------|--------|--------|
| … | … | … |

## 4. Module / Boundary Map
| Module | Responsibility | Depends On |
|--------|----------------|------------|
| … | … | … |

## 5. File Plan
| Path | Module | Action | Reason |
|------|--------|--------|--------|
| … | … | … | … |

## 6. External Integrations & Risks
### Integrations
| System | Direction | Purpose |
|--------|-----------|---------|
| … | … | … |

### Risks
- …

## 7. Rules coverage (required)

For **each** file in the **Rules registry** in this document (`02-architecture-agent.md`, section *Rules registry (must be considered)*) and any additional `*.md` rule files discovered under `docs/b-architecture/` and `docs/c-rules/`, one row. **Applicable** = this feature’s design must reflect the doc; **N/A** = doc does not apply (state why in one line).

| Rule document | Applicable (Y/N) | How this plan complies (or N/A reason) |
|---------------|------------------|----------------------------------------|
| `docs/b-architecture/a-architecture-principles-rule.md` | Y/N | … |
| `docs/b-architecture/b-anti-overengineering-rule.md` | Y/N | … |
| … | … | … |
| `docs/c-rules/19-logging-rules.md` | Y/N | … |

If compliance is only partial, set **Applicable** to **Partial** and add a bullet under **Risks** or `gaps` in front matter.

## Reuse vs Create

| Component | Decision | Reason |
|-----------|----------|--------|
| … | … | … |

## Dependency Rules

Summary (must match `docs/b-architecture/d-dependency-direction-rule.md`):

- Controllers coordinate HTTP flow only; no business orchestration in repositories from controllers.
- Services orchestrate or encapsulate integration concerns; business mutations belong in Actions where the codebase follows that split.
- Repositories / persistence do not call Services or Controllers upward.
- Cross-module dependencies use explicit, stable boundaries—no hidden imports of another module’s private internals.

Full reference: [Dependency direction rule](../../b-architecture/d-dependency-direction-rule.md) (`docs/b-architecture/d-dependency-direction-rule.md`)
```

### Optional appendix (for complex flows)

If the PRD spans multiple use cases, you may add **use-case blocks** after the Dependency Rules section for traceability (components per layer, allowed dependency arrows, inputs/outputs). Keep **§1–§7**, **Reuse vs Create**, and **Dependency Rules** as the canonical plan.

---

## Downstream consumers

* **Structure Builder Agent** — creates files from this plan.
* **Implementation Agent** — implements logic per this plan and per **§7 Rules coverage**.
* **Test Generation Agent** — derives scenarios from use cases and components.
