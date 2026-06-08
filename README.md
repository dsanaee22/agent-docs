# Documentation System

## Overview

This documentation system defines the architectural principles, engineering rules, operational playbooks, and known anti-patterns used in this project.

The goal of this documentation is to ensure that both developers and AI assistants implement features in a consistent, maintainable, and scalable way.

This system acts as a **governance layer for implementation decisions**, ensuring that the codebase evolves in a controlled and predictable manner.

---

# Documentation Structure

The documentation is organized into several main sections.

Each section serves a different purpose in the system.

## Architecture

Defines the **core architectural principles** of the system.

These documents explain how the system should be designed and structured at a high level.

Examples include:

- architectural principles
- modular boundaries
- dependency direction
- separation of concerns
- design pattern usage
- avoiding over-engineering

Architecture documents explain **why the system is designed in a certain way**.

---

## Rules

Defines **general engineering rules** that apply across the codebase.

These rules ensure code consistency, maintainability, and clarity.

Examples include:

- naming conventions
- error handling standards
- logging rules
- testing standards
- general coding guidelines

Rules describe **how code should be written**.

---

## Framework

Defines **how architectural principles are implemented using Laravel**.

These documents explain the correct usage of framework concepts such as:

- API lifecycle
- Service layer
- Action classes
- DTOs
- validation
- repositories
- policies
- events and jobs
- notifications
- caching

Framework documents describe **how architecture is applied in Laravel**.

---

## Playbooks

Playbooks define **repeatable workflows** for common development tasks.

Examples include:

- implementing a new feature
- creating a module
- writing tests
- reviewing implementation quality
- analyzing a PRD

Playbooks provide **step-by-step operational guidance**.

---

## Antipatterns

This section documents **common mistakes and dangerous design decisions** that must be avoided.

Examples include:

- fat controllers
- over-engineering
- god classes
- incorrect event usage
- cache misuse

Antipatterns help identify **design smells and risky implementations**.

---

## Meta

Meta documents describe **how the documentation system itself works**.

They define:

- document classifications
- rule precedence
- execution order for AI assistants
- documentation contribution guidelines

Meta documents ensure that the documentation system remains **structured and maintainable**.

---

## AI Software Factory (Work-agent)

Defines the **AI-driven pipeline** (PRD → agents → artifacts → implementation → review → tests) used to generate rule-compliant features.

See **[Work-agent/README.md](./Work-agent/README.md)** for the pipeline overview, artifact locations (`.ai/artifacts/`), and per-agent specifications with **output schemas**. The same overview is indexed under meta as **[ai-software-factory-architecture.md](./a-meta/ai-software-factory-architecture.md)**.

---

## Project

This section contains documentation that is **specific to this project**.

Examples include:

- module map
- domain glossary
- architecture overview
- implementation roadmap

Project documents provide **context about the actual system being built**.

---

# Recommended Workflow

When implementing a new feature, the following order should generally be followed:

1. Understand the **Product Requirements (PRD)**.
2. Review the relevant **Architecture documents**.
3. Apply the appropriate **Rules**.
4. Follow the corresponding **Playbook**.
5. Ensure no **Antipatterns** are introduced.

This workflow ensures that every implementation aligns with the system architecture and engineering standards.

---

# Purpose of This System

The documentation system exists to ensure:

- architectural consistency
- predictable implementations
- maintainable code
- reduced design mistakes
- effective collaboration between humans and AI assistants

It acts as a **shared source of truth for development decisions**.

---

# Continuous Improvement

This documentation is expected to evolve as the system grows.

New rules, playbooks, and antipatterns should be added when recurring patterns or mistakes are discovered.

All contributions should follow the documentation contribution guidelines defined in the **Meta** section.# agent-docs
