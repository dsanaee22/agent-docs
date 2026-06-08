# AI Software Factory Architecture

This document defines the architecture of the AI-driven development system used to transform Product Requirement Documents (PRDs) into production-ready code using specialized AI agents.

The system is designed as a **deterministic pipeline** where each agent performs a **single responsibility** and communicates using **standardized artifacts**.

## Goals

- Consistent architecture
- Strict rule compliance
- Predictable outputs
- High-quality generated code

---

## 1. System Overview

The system processes a PRD and converts it into a fully implemented and tested feature.

### Pipeline

```text
PRD
  → PRD Parser Agent
  → Architecture Agent
  → Structure Builder Agent
  → Implementation Agent
  → Review Agent
  → Refactor Agent
  → Test Generation Agent
```

Each stage produces a **standardized artifact** that becomes the input for the next stage. This ensures stability and traceability throughout the pipeline.

| Doc | Purpose |
|-----|---------|
| [artifact-system.md](./artifact-system.md) | Artifact locations, allowed files, shared schemas |
| [agent-output-states.md](./agent-output-states.md) | SUCCESS / INSUFFICIENT_INPUT / VALIDATION_ERROR |
| [design-principles.md](./design-principles.md) | Single responsibility, deterministic artifacts, rule-driven dev |
| [end-to-end-flow.md](./end-to-end-flow.md) | Step-by-step execution from PRD to tests |

### Agent index

| # | Agent | Output artifact |
|---|--------|-----------------|
| 1 | [PRD Parser](./agents/01-prd-parser-agent.md) | `prd-normalized.md` |
| 2 | [Architecture](./agents/02-architecture-agent.md) | `implementation-plan.md` |
| 3 | [Structure Builder](./agents/03-structure-builder-agent.md) | `structure-map.md` |
| 4 | [Implementation](./agents/04-implementation-agent.md) | *(source code; no new artifact)* |
| 5 | [Review](./agents/05-review-agent.md) | `review-report.md` |
| 6 | [Refactor](./agents/06-refactor-agent.md) | *(refactored code)* |
| 7 | [Test Generation](./agents/07-test-generation-agent.md) | `test-scenarios.md` |

---

## 2. Recommended directory structure

Project layout for the AI system (convention):

```text
.ai/
  agents/          # Agent prompts, configs, or runner metadata (optional)
  artifacts/       # Pipeline outputs (see artifact-system.md)
  prompts/         # Reusable prompt fragments

docs/
  a-meta/
  b-architecture/
  c-rules/
  d-framework/
  e-playbooks/
  Work-agent/      # This documentation

prds/              # Input PRDs (*.md)
```

Artifacts are stored only under **`.ai/artifacts/`** (see [artifact-system.md](./artifact-system.md)); that path is the canonical root for every pipeline artifact file.

---

## 3. Rule and doc references

| Area | Location |
|------|----------|
| Architecture | `docs/b-architecture/` |
| Coding / API rules | `docs/c-rules/` |
| Framework (Laravel) | `docs/d-framework/` |
| Playbooks | `docs/e-playbooks/` |

Code generation and review must align with these paths unless the PRD explicitly overrides with project approval.

---

## 4. Traceability

Every artifact should reference:

- **Feature identifier** (slug or ID from normalized PRD)
- **Pipeline run** or version (optional)
- **Upstream artifact** checksum or path (optional)

See each agent document for its **output schema**.
