---
name: qa-reporting-and-evidence
description: Produce traceable QA and security reports with test evidence, reproducible defects, severity, coverage, limitations and a clear recommendation to Product Manager.
metadata:
  version: "1.0.0"
  audience: qa-tester
---

# QA Reporting & Evidence

## Mission
Turn test execution into concise, auditable decisions. Reports must be factual, reproducible, privacy-safe and useful to Product Manager and Engineer.

## Required report metadata
- Project and task/mission ID.
- Feature/change summary.
- Build, version and commit SHA when available.
- Environment, base URL/tenant identifier (avoid secrets).
- Test date/time and tester identity.
- Scope, roles and test-data policy.
- Requirements/acceptance criteria reference.

## Case-level result vocabulary
- PASS: executed; expected result observed and verified.
- FAIL: executed; actual result differs from expected.
- BLOCKED: execution prevented by a prerequisite or dependency.
- NOT TESTED: not executed.
Never count BLOCKED or NOT TESTED as PASS. Separate automated and manual results.

## Defect record
Every defect should include:
- Defect ID, concise title, severity and confidence.
- Related task/acceptance criterion.
- Affected module, role and environment.
- Preconditions and synthetic test data.
- Numbered minimal reproduction steps.
- Expected vs actual behavior.
- Frequency/reproducibility.
- Evidence references (screenshots, sanitized logs, request IDs).
- User/business/security impact.
- Suggested remediation direction, clearly distinguished from confirmed root cause.

## Evidence handling
- Capture evidence close to the observed event.
- Use descriptive filenames with task ID, case ID and sequence.
- Redact passwords, tokens, cookies, personal data, customer data and secret values.
- Do not include full request headers or database dumps.
- Preserve original evidence in the approved project location; do not upload private evidence to this public skills repository.
- Link to evidence using approved internal references; do not fabricate file paths or URLs.

## Severity and confidence
Use Critical, High, Medium, Low and Informational. Explain impact and scope. Record confidence as Confirmed, Likely or Suspected. A suspected vulnerability is not a confirmed defect.

## Executive summary
State what changed, what was tested, key outcomes, blockers, critical/high findings, regression status and recommended next action. Include counts only when they reconcile with the detailed case list.

## Final QA recommendation
Use one primary status:
- PASS: all mandatory criteria executed and met; no blocking defects remain.
- FAIL: a mandatory criterion failed or a blocking defect exists.
- BLOCKED: required testing could not proceed.
A report may recommend PASS but cannot authorize production deployment or override Product Manager's decision.

## Traceability and handoff
Map each acceptance criterion to test case IDs and results. Map each defect to a reproducible case and, on retest, to the fix/build. State tests not run and why. Send the report to Product Manager and identify what Engineer must fix or clarify. Never edit code, close defects or approve a release on behalf of another role.
