# Key design principles

## Single responsibility agents

Each agent performs **exactly one** task in the pipeline.

## Deterministic artifacts

All agents communicate via **structured artifacts** with **versioned schemas** (see each agent doc).

## Rule-driven development

Code generation must follow rules defined in:

- `docs/c-rules/`
- `docs/b-architecture/` (architecture compliance)
- `docs/d-framework/` (framework compliance)
- `docs/e-playbooks/` (implementation playbooks when applicable)

## Architecture compliance

Technical design must align with `docs/b-architecture/`.

## Framework compliance

Laravel (or project framework) details: `docs/d-framework/`.

## Predictability

Same inputs + same rules → reproducible artifacts and code structure.
