# AI Execution Order

## Purpose

This document defines the decision-making order that AI assistants should follow when interacting with this project.

The goal is to ensure that AI-generated implementations remain consistent with the project's architecture, engineering rules, and development practices.

AI should not make decisions arbitrarily. Instead, it should follow a structured evaluation process.

---

# Core Principle

AI must prioritize **system integrity and architectural consistency** over speed of implementation.

All implementation decisions must respect the project's documentation hierarchy.

---

# Standard Execution Order

When performing any development task, AI assistants should follow this sequence:

1. Understand the Product Requirement
2. Review Relevant Architecture Documents
3. Apply Framework Implementation Guidelines
4. Follow Engineering Rules
5. Execute the Appropriate Playbook
6. Check for Antipatterns

Each step is described below.

---

# Step 1 — Understand the Product Requirement

AI must first understand the **product requirement or PRD**.

This includes identifying:

- the goal of the feature
- the expected behavior
- functional constraints
- edge cases

No implementation should begin before the requirement is clearly understood.

---

# Step 2 — Review Architecture Documents

Next, AI must check relevant architecture documents.

These define structural constraints such as:

- system modularity
- dependency direction
- separation of concerns
- architectural boundaries

Architecture decisions must always be respected unless explicitly overridden by product requirements.

---

# Step 3 — Apply Framework Implementation Guidelines

Once architectural constraints are understood, AI should consult the **Framework documents**.

These documents explain how architecture should be implemented using Laravel.

This includes guidelines for:

- API lifecycle
- service layer
- action classes
- DTO usage
- validation
- repositories
- events and jobs
- notifications
- caching

---

# Step 4 — Follow Engineering Rules

Engineering rules define coding discipline and consistency.

AI must follow rules related to:

- naming conventions
- error handling
- logging
- testing standards
- code organization

These rules ensure that the implementation remains maintainable and consistent with the rest of the codebase.

---

# Step 5 — Execute the Appropriate Playbook

Playbooks define structured workflows for performing tasks.

Examples include:

- implementing a feature
- creating a module
- writing tests
- reviewing implementations

AI should follow playbook steps to ensure that tasks are performed consistently.

---

# Step 6 — Check for Antipatterns

Before finalizing an implementation, AI must verify that no known antipatterns are introduced.

Examples include:

- fat controllers
- unnecessary abstractions
- god classes
- incorrect event usage
- cache misuse

Antipatterns act as a safety mechanism to prevent common mistakes.

---

# Execution Flow Summary

The full decision flow should follow this structure:

Requirement  
↓  
Architecture  
↓  
Framework  
↓  
Rules  
↓  
Playbook  
↓  
Antipattern Check

This ensures that implementations remain aligned with system design principles.

---

# Code Review Mode

When reviewing code instead of generating it, AI should follow this evaluation order:

1. Verify alignment with the **product requirement**
2. Check compliance with **architecture documents**
3. Validate correct usage of **framework patterns**
4. Ensure compliance with **engineering rules**
5. Identify potential **antipatterns**

This process helps maintain architectural consistency across the system.

---

# Refactoring Mode

When performing refactoring, AI should:

1. Understand the existing implementation
2. Review architecture constraints
3. Identify rule violations
4. detect antipatterns
5. improve structure without altering behavior

Refactoring should prioritize **clarity and maintainability**.

---

# Key Principle

AI should never introduce architectural violations simply to simplify implementation.

Maintaining system integrity is always more important than short-term convenience.