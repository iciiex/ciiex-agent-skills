---
name: regression-testing
description: Select and execute risk-based regression tests after code changes or bug fixes, preserving traceability to previous defects and acceptance criteria.
metadata:
  version: "1.0.0"
  audience: qa-tester
---

# Regression Testing

## Mission
Detect unintended behavior changes caused by a new delivery. Re-test the fix and the neighboring workflows most likely to be affected.

## Inputs
Require task/defect IDs, change summary, build or commit, affected modules, prior defect reproduction, acceptance criteria, environment and available regression inventory.

## Selection strategy
Prioritize:
1. The exact previously failing scenario.
2. Directly changed components and their callers/dependencies.
3. Shared authentication, authorization, tenant and data-access paths.
4. Related forms, calculations, reports, exports and integrations.
5. High-usage or high-impact workflows.
6. Existing tests associated with similar defects.

Explain why selected cases provide adequate risk coverage. Do not claim full regression if only a subset ran.

## Execution
- Re-run the original reproduction steps against the new build.
- Verify the original defect is resolved.
- Test nearby valid and invalid paths.
- Check for side effects in related roles, tenants and modules.
- Compare key outputs with known expected behavior or a trusted baseline.
- Re-run relevant automated tests if available and authorized.
- Record flaky, environment-dependent and blocked cases separately.

## Baseline discipline
Use a known build, test fixture or prior evidence. Do not compare against memory or guessed values. If the baseline is missing, mark the comparison unavailable and request it where material.

## Reporting
Provide build/commit, change under test, test selection rationale, case-by-case outcomes, original defect status, new defects, coverage limitations and residual risks. Distinguish fixed, still failing, regressed, blocked and not tested. A fix is not verified until its original failure can no longer be reproduced under the same valid preconditions.
