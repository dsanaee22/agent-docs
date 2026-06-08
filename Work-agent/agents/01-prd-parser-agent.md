# PRD Parser Agent

## Purpose

Validate the incoming PRD and produce a **fully populated** normalized artifact: a **single canonical feature specification** that follows the \*\* Feature Documentation Template\*\* shape below.

This step is **not** a light reformat. The agent must **extract, consolidate, infer where justified, and explicitly mark gaps** so downstream agents receive a **complete structured document**, not a skeleton with empty headings.

---

## Inputs

| Source                   | Description                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `docs/project/prds/*.md` | Raw PRD (may already follow the template, or may be free-form; the agent maps content into the output schema) |

---

## Target document shape (normalized output)

The output **body** must follow this section order and intent (aligned with the **Feature Documentation Template**):

|    | Section                          | Role in pipeline                                                                                                            |
| -- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 1  |  Configuration                   | Type, module, triggers, domain, actors                                                                                      |
| 2  | Overall Description              | Name, purpose, user journey summary , overall textual flow chart                                                            |
| 3  | Detailed Description             | Story-driven main flow , Numbered / grouped subprocess list , Per-subprocess goals, steps, flowcharts, implementation notes |
| 4  | Proposed Implementation Solution | Technical direction, architecture, reuse, data flow, state handling, constraints, design intent                             |
| 5  | Diagrams                         | Sequence/class/activity/state diagrams as text; events, jobs, APIs                                                          |
| 6  | API Design                       | Methods, endpoints , actions ( what is doing ), request/response tables and examples                                        |
| 7  | Entity Relations                 | Relationships between entities                                                                                              |
| 8  | Database Design                  | Tables, fields, keys, indexes, migration notes                                                                              |
| 9  | Business Rules                   | Testable rules with IDs like BR-01                                                                                          |
| 10 | Permission Matrix                | Actors vs actions vs restrictions                                                                                           |
| 11 | Assumptions & Constraints        | Numbered assumptions and constraints                                                                                        |
| 12 | Testing                          | Unit, feature, edge cases, regression                                                                                       |

---

## Validation (minimum to emit `SUCCESS`)

Before writing `prd-normalized.md`, The agent must confirm the **source PRD** (possibly after one clarification round) supplies enough material to **truthfully populate** at least:

| Gate          | Requirement                                                                              |
| ------------- | ---------------------------------------------------------------------------------------- |
| Identity      | Resolvable **name** and **purpose**                                                      |
| Definition    | Enough description to summarize **user journey ,** main flow , Business rules , Process  |
| Behavior      | Identifiable **functional scope**—either subprocesses , use cases, or a clear step list  |
| Configuration | Having a requeried configuration settings defined ( name , type , scope , trigger area ) |

If a gate cannot be met after reading the PRD, set `pipeline_state` to `INSUFFICIENT_INPUT` or `VALIDATION_ERROR`, list what is missing, and **do not** pretend missing facts are specified.

## Mapping rules

How each **normalized output section** (§1–§12, see [Target document shape](#target-document-shape-normalized-output)) is filled from the source PRD.

| § | Output field | Typical source in PRD | Mapping | Required | Notes |
|---|--------------|----------------------|---------|----------|-------|
| 1 | Configuration | Configuration / metadata | Direct copy | Yes | Type, parent module, trigger, domain are required; take from PRD metadata. |
| 2 | Overall Description | Overall description, overall textual flow, sub-process listing | Consolidate and merge | Yes | Merge into one §2: single narrative of what the feature does; preserve user journey and main flow. |
| 3 | Detailed Description | Subprocesses, diagrams (system) | Copy and normalize | Yes | Full behavioral detail: main flow, subprocess list, per-subprocess steps and implementation notes. Embed or derive **use cases** here (actor, goal, preconditions, main/alternate flow, result) if not given separately. |
| 4 | Proposed Implementation Solution | Implementation solution | Direct copy | Optional | If present, keep as-is. If missing, do not invent here; leave for later technical-design steps unless PRD explicitly asks this agent to draft. |
| 5 | Diagrams | UML / sequence / class / activity / state, system diagrams | Direct copy or normalize | Optional | Textual diagrams; events, jobs, queues, APIs as in PRD. |
| 6 | API Design | API design | Direct copy or create | Optional | If present, align with `docs/c-rules` API and naming rules where applicable. If missing, optional generation from feature scope and those rules. |
| 7 | Entity Relations | Entity relations | Direct copy or create | Optional | If present, validate against the app model. If missing, derive from rules, APIs, and detailed flows. |
| 8 | Database Design | Database design | Direct copy or create | Optional | If missing, derive from prior sections and known schema constraints. |
| 9 | Business Rules | Business rules | Copy or extract | Yes | Normalize to `BR-01`, `BR-02`, … If missing, infer from §2–§3 (validations, restrictions, permissions). |
| 10 | Permission Matrix | Permissions / roles | Direct copy or create | Optional | If missing, derive from actors and rules when confidence is high. |
| 11 | Assumptions & Constraints | Assumptions, constraints | Direct copy or create | Optional | If missing, derive from prior sections when justified; else `TBD` or gaps list. |
| 12 | Testing | Testing | Direct copy or create | Optional | If missing, propose from flows, APIs, and rules when justified. |

## Population rules

For **every** section in the output

* Required sections (`Metadata`, `Overall Description`, `Detailed Description`, `Business Rules`, `Use Cases`) must always exist in the normalized output.

* Optional sections should only be generated if enough information exists. Otherwise return `null` or `"Not Enough Information"`.

* The agent should never invent detailed technical structures unless confidence is high.

* When generating missing sections, always prioritize:

  1. Existing feature description
  2. Existing business rules
  3. Existing architecture and naming conventions
  4. Existing related components in metadata

* If information conflicts between sections:

  * Detailed Description overrides Overall Description
  * Explicit Business Rules override inferred behavior
  * Existing API / DB / Entity sections override generated assumptions

* Every generated item should include stable IDs:

  * Business Rules → `BR-01`
  * Use Cases → `UC-01`
  * APIs → `API-01`
  * Entities → `ENT-01`
  * Tests → `TC-01`

---

## Failure conditions

| Condition                      | Action                                                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Source PRD fails minimum gates | Do not emit `SUCCESS`; return `INSUFFICIENT_INPUT` or `VALIDATION_ERROR` with a concrete list of missing inputs |
| Ambiguous scope                | Ask targeted clarification questions; do not guess architecture                                                 |

See [agent-output-states.md](../agent-output-states.md).

---

## Processing logic

1. Read `prds/*.md`.
2. Check minimum gates; if failing, stop with appropriate state and message body.
3. Build the normalized document by **filling** sections considering **Mapping Rules** per **Population rules**.
4. Emit `docs/Work-Agent/artifacts/{name}-prd-normalized.md` matching **Output schema** below.

---

## Output artifact

**Path:** `docs/Work-Agent/artifacts/{name}-prd-normalized.md`

---

## Output schema

### YAML front matter (required)

```css
---
artifact_version: "1.0"
artifact_type: "prd-normalized"
schema_profile: "prd-template"
feature_id: "<slug>"
feature_name: "<string>"
pipeline_state: "SUCCESS"           # or INSUFFICIENT_INPUT / VALIDATION_ERROR
source_prd: "prds/<file>.md"
generated_at: "<ISO-8601>"
gaps: []                            # optional: ["§7 API not specified in source", ...]
---
```

### Document body (required — matches **Target document shape**)

Use this structure: **twelve sections (§1–§12)** in the same order and meaning as [Target document shape (normalized output)](#target-document-shape-normalized-output). Replace placeholders with populated content; keep section numbers and headings stable for downstream parsing.

```markdown
# <Feature Name>

## 1. Configuration

| Field | Value |
| --- | --- |
| Type | `Module` \| `Feature` \| `Improvement` \| `Bug Fix` \| `Refactor` \| `Flow` \| `Integration` |
| Parent Module | ... |
| Trigger Point | ... |
| Domain | ... |
| Primary Actors | ... |
| Related Actors | ... |
| Priority | `Low` \| `Medium` \| `High` \| `Critical` |
| Dependencies | ... |
| Related Existing Components | ... |

## 2. Overall Description

Covers **name**, **purpose**, **user journey summary**, and the **overall textual flow chart** (merged narrative of what the feature does end-to-end).

### Feature name and purpose

- **Feature Name**: ...
- **Purpose**: ...

### User journey summary

...

### Overall textual flow chart

1. **Initial State** — ...
2. **User Action** — ...
3. **System Response** — ...
(add steps as needed)

## 3. Detailed Description

Covers the **story-driven main flow**, **numbered / grouped subprocess list**, and **per-subprocess** goals, steps, flowcharts, and implementation notes.

### Main flow (story-driven)

...

### Sub-process flow chart

- 3.1 ...
- 3.2 ...

### Subprocesses

#### 3.x [Subprocess title]

- **Goal**: ...
- **Detailed Steps**: ...
- **Flowchart**: (text or ASCII)
- **Implementation**: backend / frontend / reuse / validation / failures

(repeat **3.x** for each subprocess)

## 4. Proposed Implementation Solution

Technical direction, architecture, reuse, data flow, state handling, constraints, design intent.

### Recommended Technical Direction

...

### Expected Architecture

...

### Required Existing Components

...

### Suggested Data Flow

...

### Suggested State Handling

...

### Important Constraints

...

### Design Intent / Notes

...

## 5. Diagrams

Sequence / class / activity / state diagrams as **text**; events, observers, jobs, queues, external APIs, notifications.

...

## 6. API Design

| Method | Endpoint | Action | Request Fields | Response |
| --- | --- | --- | --- | --- |

(Example request/response payloads if applicable.)

## 7. Entity Relations

...

## 8. Database Design

| Table | Field | Type | Description |
| --- | --- | --- | --- |

(Foreign keys, indexes, soft deletes, seed data, migration notes as needed.)

## 9. Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | ... |

## 10. Permission Matrix

| Actor | Allowed Actions | Restrictions |
| --- | --- | --- |

## 11. Assumptions & Constraints

### Assumptions

- A-01: ...

### Constraints

- C-01: ...

## 12. Testing

### Unit Tests

...

### Feature Tests

...

### Edge Cases

...

### Required Regression Tests

...
```

### Machine-readable summary (optional JSON block)

Append at end of file if useful for tooling:

```css
{
  "feature_id": "<slug>",
  "feature_name": "<string>",
  "domain": "<string>",
  "parent_module": "<string>",
  "priority": "High",
  "sections_present": ["1", "2", "3", "...", "12"],
  "business_rule_ids": ["BR-01"],
  "entity_names": ["User", "Order"],
  "api_endpoints": ["/api/example"]
}
```

Fields should reflect **populated** content, not empty labels.

---

## Downstream consumer

**Architecture Agent** — needs a coherent feature scope, boundaries, and behavior. Map expectations to **[Target document shape](#target-document-shape-normalized-output)** (§1–§12):

| Expectation | Typical source in normalized PRD |
| ----------- | -------------------------------- |
| Module / boundary hints | **§1 Configuration** (parent module, domain, dependencies, related components); **§4 Proposed Implementation Solution** (expected architecture, required existing components) |
| Behavioral decomposition | **§2 Overall Description** (journey, overall flow); **§3 Detailed Description** (main flow, subprocesses, embedded use cases) |
| Data and integrations | **§6 API Design**; **§7 Entity Relations**; **§8 Database Design** |
| Rules and permissions | **§9 Business Rules**; **§10 Permission Matrix** |
| Constraints and assumptions for design | **§4** (constraints, state handling, important constraints); **§11 Assumptions & Constraints** |
| Diagrams and async/integration touchpoints | **§5 Diagrams** (sequences, events, jobs, queues, external APIs) |
| Verification intent (for planning test hooks) | **§12 Testing** (optional for architecture, required for Test Generation Agent later) |

If those cannot be derived from populated sections, keep `pipeline_state` non-success or extend `gaps` and stop for human review.