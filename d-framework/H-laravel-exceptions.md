# BUSINESS LOGIC IMPLEMENTATION PLAYBOOK

---

## 1. Purpose

This document defines the standardized orchestration process for implementing any new Core Business Logic in the system.

It is invoked whenever a new core business logic feature is going to be implemented.

### The objective is to ensure that:

- Every feature strictly follows its PRD.
- Architecture rules are enforced consistently.
- API Lifecycle is respected.
- Best practices are followed.
- The system remains predictable, testable, and scalable.

No business logic implementation should begin without following this playbook.

---

## 2. Mandatory Pre-Implementation Inputs

Before writing any code, the system MUST fully analyze and understand the following:

---

### 2.0 Parse Passed Config File

**Path:** `/docs/logics/{feature-name}/config/{feature-name-config}.md`

The system must:

- Receive the correct `{feature-name}`
- Navigate to this path
- Read and analyze the config file completely

The config includes:

- Feature name
- Feature PRD reference
- Feature-level configurations
- Environment-specific behavior (if any)

Implementation must not begin without fully parsing the config.

---

### 2.1 Product Requirement Document (PRD)

**Path:** `/docs/logics/{feature-name}/prd/{feature-name}.md`

The system must extract and understand:

- Logic objective
- Key features
- Flow Chart
- Sequence Diagram
- Acceptance criteria
- Related APIs
- Error handling expectations
- Database design
- Notes & constraints

Implementation must not begin without full PRD comprehension.

---

## 3. Architectural Compliance Review

Before creating any new class, the system MUST review and comply with:

**Path:** `/AI-workflow/Rules`

This document is extremely important.

All coding approaches and implementation details MUST strictly follow the rules defined there.

Implementation must match the architecture exactly and must not deviate.

---

## 4. API Lifecycle Review

The system MUST review the main rules related to implementing a business logic.

**Path:** `/AI-workflow/Rules/apiLifeCycle.md`

All implementation must strictly follow the defined API lifecycle flow and constraints.

---

## 5. AI Execution Mode

When implementing new Business Logic, the system must:

1. Parse PRD.
2. Analyze config.
3. Review architecture rules.
4. Review API lifecycle rules.
5. Generate structured implementation plan.
6. Implement in defined execution order.
7. Generate test plan.
8. Perform compliance checklist.
9. Output final code only after all checks pass.
10. **DO NOT CREATE ANY MD FILE.**

The system must never directly generate code without completing these steps.

---

## 6. Final Principle

Consistency over cleverness.

Every new feature must look predictable, structured, and fully aligned with the architecture.

This document is mandatory for all new Core Business Logic implementations.