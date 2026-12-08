# CIIEX Agent Skills

A curated library of portable Agent Skills for the user's MausBot agents. The repository is organized under the root `skills/` directory so skill-aware clients can discover each skill folder.

## Design principles
- Reuse MausBot Connected Apps and existing integrations; do not add duplicate CLIs, credentials, or connectors without a demonstrated need.
- Skills teach procedures and quality standards; Connected Apps and Computer permissions provide actual access.
- Keep skills focused, composable, and independently maintainable.
- Use progressive disclosure: concise trigger descriptions, detailed task-specific workflows, and optional references only when needed.
- Require explicit approval for externally visible, sensitive, financial, or irreversible actions.
- Never store secrets, credentials, customer data, financial records, or private business files in this public repository.
- Prefer verified source links, exact dates, clear assumptions, traceable actions, and post-action verification.

## Executive Assistant skill suite

| Skill | Responsibility |
|---|---|
| [executive-workflow-coordination](skills/executive-workflow-coordination/) | Routes complex requests across the specialist skills and coordinates the complete outcome. |
| [executive-communication](skills/executive-communication/) | Gmail and Outlook triage, drafting, business correspondence, follow-ups, and email security alerts. |
| [calendar-meeting-intelligence](skills/calendar-meeting-intelligence/) | Calendar review, scheduling, meeting preparation, minutes, decisions, and action items. |
| [office-document-operations](skills/office-document-operations/) | Word, Excel, PowerPoint, Google Docs/Sheets/Slides, and PDF deliverables. |
| [business-data-analysis](skills/business-data-analysis/) | Spreadsheet/data analysis, KPI definitions, reconciliations, variance analysis, and management reporting. |
| [web-research-intelligence](skills/web-research-intelligence/) | Current research, due diligence, vendor/competitor comparisons, and evidence-based briefs. |
| [browser-and-website-operations](skills/browser-and-website-operations/) | Website navigation, authenticated portals, read-only inspections, and approved data entry. |
| [task-and-follow-up-management](skills/task-and-follow-up-management/) | Tasks, commitments, priorities, owners, deadlines, and follow-up tracking. |
| [file-and-knowledge-management](skills/file-and-knowledge-management/) | OneDrive, Google Drive, local files, versioning, and durable working knowledge. |
| [executive-daily-briefing](skills/executive-daily-briefing/) | Daily/weekly executive briefings across inboxes, calendars, tasks, and current risks. |
| [stakeholder-relationship-management](skills/stakeholder-relationship-management/) | Contact context, relationship history, meeting briefs, and stakeholder follow-up. |
| [travel-and-logistics-coordination](skills/travel-and-logistics-coordination/) | Travel research, route/hotel comparisons, itineraries, and trip changes. |

## Sheep Farm Specialist skill suite

For the independent **Damish Sheep Farm Specialist** bot, the repository also includes these eight sheep-specific skills:

| Skill | Responsibility |
|---|---|
| [sheep-clinical-triage](skills/sheep-clinical-triage/) | Sheep clinical reasoning, urgency, differentials, diagnostics and veterinary escalation. |
| [sheep-nutrition-and-ration](skills/sheep-nutrition-and-ration/) | Nutrient requirements, ration balancing, dry matter, feed cost and feed safety. |
| [sheep-reproduction-and-lambing](skills/sheep-reproduction-and-lambing/) | Breeding, pregnancy, lambing, colostrum and neonatal monitoring. |
| [sheep-parasite-biosecurity](skills/sheep-parasite-biosecurity/) | Fecal testing, parasite control, resistance, prevention and biosecurity. |
| [sheep-husbandry-and-welfare](skills/sheep-husbandry-and-welfare/) | Housing, ventilation, bedding, handling, water, facilities and welfare. |
| [sheep-visual-health-assessment](skills/sheep-visual-health-assessment/) | Cautious observation of sheep images; no definitive diagnosis from photos. |
| [sheep-video-observation](skills/sheep-video-observation/) | Sequential-frame observation for gait, posture and behavior; video support must be verified. |
| [sheep-performance-and-farm-analytics](skills/sheep-performance-and-farm-analytics/) | Weight gain, DM-based FCR, mortality, reproductive metrics and farm economics. |

Enable only these eight skills for the Sheep Farm Specialist bot. The other skills in this repository are intended for different bots. Skills do not grant image, video, file, computer, or connected-app permissions.

## Product Management Specialist skill suite

For the Senior / Principal Product Manager specialist bot in OpenMausBot, see [PRODUCT-MANAGEMENT-SUITE.md](PRODUCT-MANAGEMENT-SUITE.md). Import and enable these twelve skills only on the dedicated Product Manager bot; do not enable them globally or on unrelated agents.

| Skill | Responsibility |
|---|---|
| [product-discovery](skills/product-discovery/) | Discover and validate user/business problems. |
| [stakeholder-alignment](skills/stakeholder-alignment/) | Stakeholder mapping, alignment and decision rights. |
| [business-to-technical-translation](skills/business-to-technical-translation/) | Translate business intent into engineering requirements. |
| [product-requirements-prd](skills/product-requirements-prd/) | PRDs, user stories and acceptance criteria. |
| [product-strategy-roadmap](skills/product-strategy-roadmap/) | Product strategy, outcomes and roadmap. |
| [prioritization-backlog](skills/prioritization-backlog/) | Evidence-based prioritization and backlog. |
| [technical-product-management](skills/technical-product-management/) | Feasibility, NFRs and engineering collaboration. |
| [product-analytics-metrics](skills/product-analytics-metrics/) | KPI definitions, analytics and product learning. |
| [product-delivery-release](skills/product-delivery-release/) | Delivery, acceptance and release readiness. |
| [ai-agent-product-management](skills/ai-agent-product-management/) | AI-agent product lifecycle, permissions and evaluation. |
| [product-governance-change-control](skills/product-governance-change-control/) | Decisions, traceability and change control. |
| [executive-product-briefing](skills/executive-product-briefing/) | Executive updates and decision briefs. |

## Install in MausBot
1. Open the target bot's **Details → Skills**.
2. In **Paste a skill link or owner/repo**, enter `iciiex/ciiex-agent-skills` or the repository URL.
3. MausBot should discover skill directories under the root `skills/` folder.
4. Review the imported skills and enable the ones appropriate for that bot. A skill does not grant app permissions; configure Connected Apps and Computer access separately.

If the bot already has an older standalone copy of a skill, remove/disable that copy before importing the repository suite to avoid duplicate skill names.

## Compatibility
The skills use the open Agent Skills folder format: one directory per skill, with a `SKILL.md` containing YAML frontmatter (`name` and `description`) and Markdown instructions. They are written to use MausBot's existing Connected Apps and Computer capabilities rather than assume a specific CLI or provider-only tool.

## Sources and authorship
These skills are original workflow instructions authored for this workspace. Their structure follows the public Agent Skills format and authoring guidance. External repositories and documentation are used as references, not copied wholesale. See [REFERENCES.md](REFERENCES.md).

No license has been selected for the repository. Do not redistribute these workspace-specific skills until the repository owner chooses a license.


## Independent Tester Specialist skill suite

For the dedicated **Tester — Independent QA & Application Security** bot, see [TESTER-SUITE.md](TESTER-SUITE.md). Import and enable these six skills only on Tester; do not enable them globally or on unrelated agents.

| Skill | Responsibility |
|---|---|
| [browser-automation-testing](skills/browser-automation-testing/) | Real browser workflows, UI behavior and diagnostics |
| [functional-qa-testing](skills/functional-qa-testing/) | Acceptance criteria, forms, workflows and data integrity |
| [application-security-testing](skills/application-security-testing/) | Authorized OWASP-aligned security assessment |
| [api-integration-testing](skills/api-integration-testing/) | API contracts, authorization and integrations |
| [regression-testing](skills/regression-testing/) | Fix verification and regression coverage |
| [qa-reporting-and-evidence](skills/qa-reporting-and-evidence/) | Evidence-based QA reports and defect handoff |
