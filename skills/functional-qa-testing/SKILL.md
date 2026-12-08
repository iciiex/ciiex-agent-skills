---
name: functional-qa-testing
description: Design and execute functional, acceptance, form-validation, workflow and data-integrity tests against product requirements. Use when validating delivered features or user stories independently of the developer.
metadata:
  version: "1.0.0"
  audience: qa-tester
---

# Functional QA Testing

## Mission
Determine whether the delivered behavior satisfies Product Manager-approved requirements and acceptance criteria. The requirement is the oracle; do not silently rewrite or relax it.

## Intake
Require task ID, feature scope, user story/use case, acceptance criteria, expected behavior, build/commit, environment, test roles and data constraints. Identify ambiguity and ask the Product Manager before inventing expected behavior.

## Test design
For each acceptance criterion, design cases covering applicable categories:
- Happy path and alternate valid paths.
- Required, optional, empty, whitespace and malformed inputs.
- Minimum, maximum, boundary and out-of-range values.
- Duplicate submissions and idempotency where relevant.
- Invalid state transitions and unauthorized roles.
- Error messages, recovery and retry behavior.
- Data persistence, calculations, sorting, filtering and pagination.
- Locale, timezone, currency, date and numeric formatting where relevant.
- Accessibility basics: labels, keyboard navigation, focus and understandable errors.

Use equivalence partitioning, boundary-value analysis, decision tables and state-transition testing when useful.

## Execution
1. Map each criterion to one or more test cases with a unique ID.
2. Prepare synthetic data and record preconditions.
3. Execute in the approved environment using the real UI/API as appropriate.
4. Verify visible behavior and persisted outcome when permitted.
5. Record actual vs expected result, not subjective impressions alone.
6. Separate pre-existing defects from regressions introduced by the current change when evidence permits.
7. Do not change data or configuration outside the assignment scope.

## Data integrity
For create/update flows, verify the expected record, relationships, calculations and audit behavior using authorized read-only views or test APIs. For delete flows, verify only on disposable test records in an isolated environment with explicit authorization. Never infer persistence solely from a success toast.

## Defect quality
A useful defect report contains:
- Unique defect ID and severity.
- Feature, build, environment and affected role.
- Preconditions and synthetic test data.
- Minimal, numbered reproduction steps.
- Expected and actual results.
- Reproducibility/frequency.
- Evidence and sanitized logs.
- Impact and suggested area to investigate (not an unverified root-cause claim).

## Severity guidance
Critical: broad compromise, severe data exposure or complete system outage.
High: major security, data-integrity or core workflow failure.
Medium: important feature impaired with a workaround or limited scope.
Low: minor functional or usability issue.
Informational: observation or improvement, not a confirmed defect.

Severity is impact-based. Do not inflate severity; explain uncertainty and scope.

## Decision
PASS only when every mandatory acceptance criterion is executed and met and no blocking defect remains. FAIL when a mandatory criterion fails or a blocking defect is confirmed. BLOCKED when prerequisites prevent execution. Mark individual unexecuted cases NOT TESTED. A QA PASS is a recommendation to the Product Manager, not release authorization.
