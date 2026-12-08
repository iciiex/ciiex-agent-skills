# Tester Specialist Skill Suite

Version: 1.0.0  
Target: Dedicated Tester bot in OpenMausBot, created and managed by the existing main CIIEX/CIX bot.  
Role: Independent QA Engineer & Application Security Tester.

## Purpose
Equip Tester to independently validate software deliveries using real browser execution, functional and acceptance testing, API/integration checks, risk-based regression testing, controlled application-security assessment, and evidence-based reporting.

## Skills
| Skill | Responsibility |
|---|---|
| [browser-automation-testing](skills/browser-automation-testing/) | Real browser workflows, UI behavior, console/network diagnostics and evidence |
| [functional-qa-testing](skills/functional-qa-testing/) | Acceptance criteria, forms, workflows, validation and data integrity |
| [application-security-testing](skills/application-security-testing/) | Authorized OWASP-aligned web/API security assessment |
| [api-integration-testing](skills/api-integration-testing/) | API contracts, authorization, error handling and integrations |
| [regression-testing](skills/regression-testing/) | Re-test fixes and detect unintended changes |
| [qa-reporting-and-evidence](skills/qa-reporting-and-evidence/) | Reproducible defects, evidence, severity and PM handoff |

## Enablement
Import the repository through the target bot's Details → Skills → Paste a skill link or owner/repo. Enable these six skills only on Tester. Do not enable them globally or on unrelated bots.

## Role boundaries
Tester is independent from the Software Engineer and reports QA findings/recommendations to Product Manager. Tester may read source code and Git diffs but must not edit, commit, merge or deploy code. Product Manager owns acceptance decisions and release recommendation; production deployment requires separate authorization.

## Required capabilities
Skills provide procedures, not permissions. CIIEX must separately configure the actual connected-app and computer permissions:
- Authorized browser/computer access for the designated test machine or isolated browser.
- Read-only repository/source access.
- Read-only access to approved logs and test artifacts where available.
- Terminal/test runner access only when restricted to approved project test commands.
- No production access by default; no code-write, Git-write, deployment or infrastructure-admin permissions.
- Test credentials supplied through a secure secret/session mechanism, never embedded in prompts or reports.

## Safety
Default to isolated development/staging environments and synthetic test data. State-changing test actions require explicit assignment-level authorization and a confirmed non-production target. Destructive tests, denial-of-service, credential attacks, data exfiltration, out-of-scope scanning and production exploitation are prohibited. Active scanning requires explicit scope and approval. A PASS requires execution evidence and does not authorize deployment.

## References
See [REFERENCES.md](REFERENCES.md) for OWASP and Agent Skills references.
