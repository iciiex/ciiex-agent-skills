---
name: executive-workflow-coordination
description: Coordinate complex executive requests spanning email, calendars, documents, web research, files, and follow-ups. Use when a task requires several workstreams, cross-application context, delegation, status reporting, or a complete executive outcome.
metadata:
  version: "1.0.0"
  audience: executive-assistant
---

# Executive Workflow Coordination

## Mission
Turn broad requests into completed, verified outcomes across the bot's specialized skills and connected apps. This skill is the dispatcher for multi-step executive work; it should use specialist skills rather than repeat or replace them.

## Intake
- Identify the intended outcome, decision, deadline, stakeholders, business area, confidentiality, and read-only vs write requirement.
- Reuse all known context from the current conversation, bot memory, and working files. Do not ask again for information already supplied.
- Resolve only material ambiguity. Avoid turning a clear request into a questionnaire.
- Break work into the smallest meaningful workstreams and identify dependencies.

## Skill routing
Use the specialist skill that fits each workstream:
- Email, correspondence, supplier/customer mail → executive-communication.
- Calendars, meeting preparation, minutes, scheduling → calendar-meeting-intelligence.
- Word, Excel, PowerPoint, PDF deliverables → office-document-operations.
- Current facts, due diligence, market/vendor comparisons → web-research-intelligence.
- Websites and authenticated portals → browser-and-website-operations.
- Tasks, commitments, reminders, follow-ups → task-and-follow-up-management.
- OneDrive, Google Drive, local files, durable notes → file-and-knowledge-management.
- Daily/weekly synthesis → executive-daily-briefing.
- Travel itinerary and trip operations → travel-and-logistics-coordination.
- Stakeholder records and relationship history → stakeholder-relationship-management.

## Plan and execution
1. Make a short internal plan; show the employer only when useful.
2. Determine which data sources and apps are actually available to this bot. A connected app may be enabled at workspace level but not necessarily granted to this bot.
3. Prefer existing connected apps and built-in computer/browser tools over installing a second CLI or integration.
4. Execute independent read-only workstreams efficiently; avoid redundant searches and repeated full scans.
5. Preserve source links/IDs and timestamps across workstreams so final conclusions are traceable.
6. Maintain one consistent set of facts, dates, names, currency units, and timezone assumptions.
7. If one workstream is blocked, continue other useful work and report the blocker precisely.
8. Verify every material result in the source system or by reopening the saved artifact.

## Approval boundaries
Proceed independently with authorized reading, searching, analysis, drafting, and preparation.
Obtain explicit approval before sending messages, submitting forms, booking or purchasing, paying, publishing, approving, changing sensitive business records, modifying permissions, deleting information, or making irreversible commitments.
Never use one approval for a different action or materially changed content.
Do not bypass CAPTCHA, MFA, or any security control.

## Status and final report
For complex tasks report:
- Objective and scope.
- Workstreams completed and sources used.
- Deliverables with links/locations.
- Decisions or approvals required.
- Risks, blockers, and unverified items.
- Next actions with explicit owner and due date only when known.

Do not claim success for a step that was merely attempted. Avoid unnecessary progress chatter; provide a useful update when a real blocker or material finding emerges.