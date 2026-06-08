# Documentation System Overview

## Purpose

This documentation system defines the architectural knowledge, engineering rules, and operational workflows used in this project.

Its primary purpose is to create a **structured and reliable decision framework** for both developers and AI assistants.

Instead of relying on implicit knowledge, the system makes design principles and engineering practices explicit.

---

# Design Philosophy

The documentation system is designed around the idea that **good software development requires structured decision making**.

To support this, the documentation separates knowledge into several distinct layers:

- Architecture
- Rules
- Framework
- Playbooks
- Antipatterns
- Meta
- Project

Each layer has a specific responsibility and should not overlap unnecessarily with others.

---

# Architectural Layers of the Documentation

The documentation system follows a layered structure where each layer builds on top of the previous one.

## 1. Architecture

Architecture documents define **how the system should be designed**.

These documents contain high-level principles such as:

- separation of concerns
- modular boundaries
- dependency direction
- design pattern usage
- avoiding over-engineering

Architecture answers the question:

> How should the system be structured?

---

## 2. Rules

Rules define **engineering standards and coding conventions**.

These documents ensure that the codebase remains consistent and maintainable.

Examples include:

- naming conventions
- error handling standards
- testing rules
- logging guidelines

Rules answer the question:

> How should code be written?

---

## 3. Framework

Framework documents explain **how architectural principles are implemented using Laravel**.

They describe how to correctly use framework components such as:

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

Framework documents answer the question:

> How do we apply architecture using Laravel?

---

## 4. Playbooks

Playbooks define **repeatable workflows** for common development tasks.

These documents guide developers and AI assistants through structured processes such as:

- implementing a new feature
- analyzing requirements
- creating tests
- reviewing implementations

Playbooks answer the question:

> How should a task be executed step by step?

---

## 5. Antipatterns

Antipatterns document **dangerous or incorrect design practices** that should be avoided.

These documents help detect and prevent:

- poor architectural decisions
- maintainability issues
- incorrect use of framework components

Antipatterns answer the question:

> What mistakes must be avoided?

---

## 6. Meta

Meta documents describe **how the documentation system itself works**.

They define:

- document types
- rule precedence
- execution order
- documentation contribution guidelines

Meta documents ensure that the documentation system remains organized and consistent.

---

## 7. Project

Project documents describe **the actual system being built**.

These documents provide context about:

- modules
- domain concepts
- system architecture
- implementation priorities

Project documentation connects the general guidelines to the real system.

---

# How the Documentation Should Be Used

When implementing or reviewing code, the recommended order is:

1. Understand the **requirements or PRD**.
2. Review the relevant **Architecture documents**.
3. Apply the appropriate **Rules**.
4. Follow the corresponding **Playbook**.
5. Check for potential **Antipatterns**.

This process ensures that implementations follow the system architecture and engineering standards.

---

# Relationship Between Documents

The different documentation layers work together.

Architecture defines the **design principles**.

Rules define **engineering constraints**.

Framework documents describe **technical implementation**.

Playbooks define **execution workflows**.

Antipatterns highlight **common design mistakes**.

Together they form a structured knowledge system that guides development decisions.

---

# Evolution of the Documentation

This documentation system is expected to evolve as the project grows.

New rules, playbooks, and antipatterns may be introduced when recurring patterns or issues are discovered.

However, changes should always preserve the **clear separation of responsibilities between documentation layers**.

This helps maintain clarity and prevents the documentation from becoming disorganized.