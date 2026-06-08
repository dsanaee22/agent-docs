# AI Software Factory Architecture

> **Canonical detail:** Agent specifications, artifact schemas, and supporting docs live under [`docs/Work-agent/`](../Work-agent/README.md). This file mirrors the Work-agent overview for the meta documentation index.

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
| [artifact-system.md](../Work-agent/artifact-system.md) | Artifact locations, allowed files, shared schemas |
| [agent-output-states.md](../Work-agent/agent-output-states.md) | SUCCESS / INSUFFICIENT_INPUT / VALIDATION_ERROR |
| [design-principles.md](../Work-agent/design-principles.md) | Single responsibility, deterministic artifacts, rule-driven dev |
| [end-to-end-flow.md](../Work-agent/end-to-end-flow.md) | Step-by-step execution from PRD to tests |

### Agent index

| # | Agent | Output artifact |
|---|--------|-----------------|
| 1 | [PRD Parser](../Work-agent/agents/01-prd-parser-agent.md) | `prd-normalized.md` |
| 2 | [Architecture](../Work-agent/agents/02-architecture-agent.md) | `implementation-plan.md` |
| 3 | [Structure Builder](../Work-agent/agents/03-structure-builder-agent.md) | `structure-map.md` |
| 4 | [Implementation](../Work-agent/agents/04-implementation-agent.md) | *(source code; no new artifact)* |
| 5 | [Review](../Work-agent/agents/05-review-agent.md) | `review-report.md` |
| 6 | [Refactor](../Work-agent/agents/06-refactor-agent.md) | *(refactored code)* |
| 7 | [Test Generation](../Work-agent/agents/07-test-generation-agent.md) | `test-scenarios.md` |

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
  Work-agent/      # Pipeline agent specs and artifacts documentation

prds/              # Input PRDs (*.md)
```

Artifacts are stored under **`.ai/artifacts/`** (see [artifact-system.md](../Work-agent/artifact-system.md)).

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

See each agent document under [`docs/Work-agent/agents/`](../Work-agent/agents/) for its **output schema**.
