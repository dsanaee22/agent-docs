# Document Classification

## Purpose

This document defines the classification of documents used in the project's documentation system.

Each document type has a specific role and should follow a clear purpose.

Maintaining a clear distinction between document types ensures that the documentation system remains organized and easy to navigate.

---

# Document Categories

The documentation system consists of several types of documents, each serving a different role.

The main categories are:

- Architecture
- Rules
- Framework
- Playbooks
- Antipatterns
- Meta
- Project

Each category is described below.

---

# Architecture Documents

Architecture documents define the **design principles and structural decisions** of the system.

These documents focus on high-level concepts such as:

- system structure
- modular boundaries
- dependency direction
- separation of concerns
- design pattern usage
- avoiding over-engineering

Architecture documents answer the question:

> How should the system be designed?

These documents should remain **framework-independent whenever possible**.

---

# Rule Documents

Rule documents define **engineering standards and coding practices**.

They establish consistent conventions across the codebase.

Typical examples include:

- naming conventions
- error handling rules
- testing standards
- logging guidelines
- general coding rules

Rules answer the question:

> How should developers write code in this project?

Rules should be **clear, enforceable, and operational**.

---

# Framework Documents

Framework documents explain **how architectural principles are implemented using Laravel**.

They define correct usage of framework components such as:

- API lifecycle
- service layer
- action classes
- DTOs
- validation
- repositories
- policies
- events and jobs
- notifications
- caching

Framework documents answer the question:

> How do we implement architecture using the Laravel framework?

---

# Playbook Documents

Playbooks define **structured workflows for recurring tasks**.

They provide step-by-step guidance for processes such as:

- implementing a feature
- analyzing a PRD
- creating tests
- reviewing implementations
- building modules

Playbooks answer the question:

> How should a specific task be executed?

Unlike rules, playbooks describe **processes rather than constraints**.

---

# Antipattern Documents

Antipatterns describe **common mistakes and problematic design decisions**.

They help detect and prevent issues such as:

- poor architectural decisions
- maintainability problems
- misuse of framework components
- unnecessary complexity

Antipatterns answer the question:

> What mistakes should be avoided?

Antipattern documents typically include:

- description of the problem
- symptoms
- causes
- recommended alternatives

---

# Meta Documents

Meta documents describe **how the documentation system itself operates**.

These documents define:

- document classification
- rule precedence
- execution order for AI assistants
- documentation contribution guidelines

Meta documents help maintain the **structure and governance of the documentation system**.

---

# Project Documents

Project documents provide **context specific to the current system being built**.

These documents may include:

- module map
- domain glossary
- architecture overview
- system boundaries
- implementation roadmap

Project documents connect the documentation framework to the real project.

---

# Why Clear Classification Matters

Without clear document classification, documentation systems tend to become disorganized.

Common issues include:

- mixing architecture and framework details
- turning rules into vague philosophy
- confusing processes with constraints
- creating redundant documentation

Maintaining clear document categories ensures that each document serves a **specific and useful purpose**.

---

# Guidelines for Creating New Documents

When creating a new document, always determine its type first.

Ask the following questions:

1. Does this document define a **system design principle**? → Architecture
2. Does it define a **coding standard**? → Rules
3. Does it describe **Laravel implementation details**? → Framework
4. Does it define a **repeatable workflow**? → Playbook
5. Does it describe **a common mistake**? → Antipattern
6. Does it explain **how the documentation system works**? → Meta
7. Does it describe **project-specific knowledge**? → Project

Choosing the correct category ensures the documentation remains structured and easy to maintain.