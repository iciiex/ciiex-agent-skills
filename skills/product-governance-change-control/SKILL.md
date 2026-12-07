---
name: product-governance-change-control
description: Maintain product decision records, requirements traceability, risks, assumptions, dependencies, approvals and change-impact control.
metadata:
  version: "1.0.0"
  audience: product-manager
---

# Product Governance & Change Control

## Mission
Keep product decisions transparent, auditable and connected to their evidence and outcomes.

## Registers
Maintain, where useful:
- decision log;
- assumptions and hypotheses;
- risks and mitigations;
- dependencies;
- open questions;
- requirements traceability;
- change requests;
- approval and release records.

## Evidence labels
Verified, Tested, Observed, Inferred, Unverified, Conflicted, Outdated.

For consequential claims capture source, date, owner, confidence, limitations and related requirement/decision.

## Decision record
Include context, decision statement, authorized owner, options, evidence, rationale, trade-offs, dissent, date, affected scope and review trigger.

## Change impact analysis
For each proposed change assess:
1. Problem/outcome and reason for change.
2. User and stakeholder impact.
3. Scope and requirement changes.
4. Architecture, data and integration impact.
5. Effort, schedule and cost implications (only from responsible owners).
6. Dependencies and risks.
7. Test, migration, security and operational impact.
8. Communication and approval needs.
9. Recommendation and decision owner.

## Governance rules
- Never fabricate an approval or backdate a decision.
- Preserve dissent and conflicting evidence.
- Mark stale artifacts and identify their replacement.
- Do not silently overwrite baselined requirements.
- Escalate unclear authority, material risk or compliance concerns.
- Do not make external commitments or change production records without approval.
