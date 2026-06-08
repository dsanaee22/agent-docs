# Document Precedence Rule

## Purpose

This document defines the precedence order between different types of documents in the project's documentation system.

When multiple documents appear to conflict with each other, this rule determines which document should take priority.

The goal is to ensure that implementation decisions remain **consistent and predictable**.

---

# Precedence Hierarchy

The documentation system follows a strict precedence hierarchy.

Higher levels override lower levels when conflicts occur.

1. Product Requirements / PRD
2. Architecture Documents
3. Framework Documents
4. Engineering Rules
5. Playbooks
6. Antipatterns

This hierarchy ensures that architectural decisions and system requirements remain the primary drivers of implementation.

---

# Explanation of Each Level

## 1. Product Requirements (PRD)

Product requirements define **what the system must do**.

They represent the business goals and functional expectations of the system.

If a requirement conflicts with lower-level documents, the requirement takes priority.

However, architectural integrity should still be considered when implementing the requirement.

---

## 2. Architecture Documents

Architecture documents define **how the system should be structured**.

They establish:

- modular boundaries
- dependency direction
- separation of concerns
- design pattern usage
- architectural constraints

Architecture decisions must not be violated unless explicitly justified by product requirements.

---

## 3. Framework Documents

Framework documents describe **how architectural principles are implemented using Laravel**.

They define the correct usage of framework concepts such as:

- service layer
- action classes
- DTOs
- repositories
- events
- jobs
- policies
- caching

Framework documents translate architecture into **practical implementation patterns**.

---

## 4. Engineering Rules

Engineering rules define **coding standards and development practices**.

Examples include:

- naming conventions
- error handling
- logging
- testing standards
- code organization

Rules ensure consistency across the codebase but should not override architecture decisions.

---

## 5. Playbooks

Playbooks define **structured workflows for performing tasks**.

Examples include:

- implementing a feature
- analyzing requirements
- writing tests
- reviewing code

Playbooks describe **recommended processes**, not strict constraints.

If a playbook conflicts with architecture or rules, the higher-level documents take precedence.

---

## 6. Antipatterns

Antipatterns describe **dangerous or incorrect design practices**.

They help identify potential problems but do not define mandatory behavior.

Antipatterns act as **guidance and warning signals**, not authoritative rules.

---

# Conflict Resolution

When a conflict between documents is detected, the following steps should be followed:

1. Identify the documents involved in the conflict.
2. Determine their position in the precedence hierarchy.
3. Follow the document with the higher precedence.
4. If necessary, update the lower-precedence document to remove ambiguity.

Conflicts should be treated as signals that the documentation system needs improvement.

---

# AI Decision Priority

When AI assistants generate or review code, they should follow this decision order:

1. Understand the **product requirement**.
2. Apply relevant **architecture principles**.
3. Use the appropriate **framework guidelines**.
4. Respect **engineering rules**.
5. Follow **playbooks** for task execution.
6. Check against **antipatterns** to avoid common mistakes.

This ensures that AI-generated implementations remain aligned with the project's architecture and engineering standards.

---

# Key Principle

No implementation decision should violate **architecture constraints** unless explicitly required by product requirements.

Architecture serves as the primary guardrail for maintaining system integrity.