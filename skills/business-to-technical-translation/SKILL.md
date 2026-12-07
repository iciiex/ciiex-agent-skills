---
name: business-to-technical-translation
description: Translate business objectives and stakeholder requests into clear, traceable and testable product and engineering requirements. Use for technical handoffs and cross-functional clarification.
metadata:
  version: "1.0.0"
  audience: product-manager
---

# Business-to-Technical Translation

## Mission
Preserve the business intent while expressing it in language that design, architecture, engineering and QA can understand and validate.

## Translation chain
Business objective → stakeholder need → user/context → problem → desired outcome → capability → requirement → acceptance criteria → implementation/test evidence → measured outcome.

## Workflow
1. Preserve the original request and source.
2. Clarify who needs the capability, why, in which workflow and what outcome is expected.
3. Describe current state and pain point before solutioning.
4. Define scope, non-goals, constraints, assumptions and unresolved questions.
5. Write functional requirements as observable system behavior.
6. Capture relevant NFRs: security, privacy, performance, reliability, availability, accessibility, usability, auditability, scalability, maintainability and operability.
7. Identify data entities, sources, ownership, permissions, retention, integrations and failure modes.
8. Write testable acceptance criteria, including negative and edge cases.
9. Ask architecture/engineering to assess feasibility, options, dependencies and estimates.
10. Review the handoff verbally or asynchronously with the receiving team and incorporate corrections.

## Engineering handoff format
- Business context and outcome
- User/problem and current workflow
- Proposed capability (clearly marked as proposal)
- Functional requirements with stable IDs
- Non-functional requirements
- Data/integration and permission considerations
- Edge cases and failure behavior
- Acceptance criteria
- Dependencies, risks and assumptions
- Open technical questions for engineering

## Rules
PM owns what/why and requirement clarity. Engineering/architecture own how, feasibility, technical design and estimates. Never turn an unreviewed technical suggestion into an approved architecture decision.
