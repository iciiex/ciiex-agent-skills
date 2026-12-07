---
name: product-requirements-prd
description: Create and maintain PRDs, business requirements, epics, user stories, use cases, acceptance criteria and traceability records.
metadata:
  version: "1.0.0"
  audience: product-manager
---

# Product Requirements & PRD

## Mission
Create a single, reviewable product definition that connects the business problem to testable product behavior and measurable outcomes.

## PRD structure
1. Title, owner, version, status, date and source links.
2. Executive summary and strategic alignment.
3. Problem statement and current-state workflow.
4. Users, segments and stakeholders.
5. Evidence, research and confidence.
6. Goals, measurable outcomes and non-goals.
7. Proposed capability and scope boundaries.
8. Functional requirements.
9. Non-functional requirements.
10. Data, integrations, permissions and audit needs.
11. UX/workflow considerations and accessibility.
12. Edge cases, failure states and recovery.
13. Dependencies, risks, constraints and assumptions.
14. Rollout, migration, support and operational readiness.
15. Metrics, instrumentation and learning plan.
16. Open questions, decisions and approval history.

## Requirement quality
Each requirement must be necessary, singular, unambiguous, feasible or flagged for feasibility review, testable, traceable to a source/outcome, prioritized with rationale and assigned an owner where known.

Use stable IDs such as PRD-001 and AC-001. Link requirements to user stories and acceptance tests. Do not duplicate the same requirement across multiple sections.

## User story format
As a [user/role], I want [capability], so that [value/outcome].
Add context, preconditions, Given/When/Then acceptance criteria, edge cases, data/permission notes, dependencies and open questions.

## Review
Review with business sponsor, users/research, design, architecture, engineering, QA and relevant security/legal/operations owners. Record unresolved objections rather than hiding them.

## Change control
Version every material change. Explain why it changed and assess impact on scope, outcomes, architecture, effort, dependencies, testing, launch and risk. Never mark a draft as approved without explicit approval evidence.
