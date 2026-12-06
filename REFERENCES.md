# References and Design Sources

This repository contains original, workspace-specific workflow instructions. These sources informed the skill format, authoring approach, and capability design. Their files are not copied wholesale into this repository.

## Agent Skills format and authoring

- Microsoft Agent Skills documentation: https://github.com/microsoft/skills/blob/main/.github/docs/skills.md
  - Folder-per-skill structure, required SKILL.md, YAML frontmatter, and progressive disclosure.
- Anthropic Agent Skills overview: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
  - Required metadata and authoring/security guidance.
- Anthropic public skills repository: https://github.com/anthropics/skills
  - Examples of reusable task workflows and bundled resource patterns.
- Anthropic Skill Creator: https://github.com/anthropics/skills/tree/main/skills/skill-creator
  - Skill design, clear triggering descriptions, iterative improvement, and avoiding unnecessary verbosity.

## Specialist references considered

- Anthropic document skills:
  - Word: https://github.com/anthropics/skills/tree/main/skills/docx
  - PDF: https://github.com/anthropics/skills/tree/main/skills/pdf
  - PowerPoint: https://github.com/anthropics/skills/tree/main/skills/pptx
  - Spreadsheets: https://github.com/anthropics/skills/tree/main/skills/xlsx
  These are sophisticated implementations with supporting scripts and runtime assumptions. The current MausBot suite uses portable workflow guidance and its existing app/file tools; the external implementations are references, not assumed to be installed.
- Google Workspace CLI skills: https://github.com/googleworkspace/cli/tree/main/skills
  These are specific to the separate gws command-line tool and require that tool and its own authentication. They were not made a dependency because this bot already has Google Workspace Connected Apps.

## Compatibility and security notes

- A skill teaches the agent how to perform a workflow; it does not grant application permissions or create OAuth connections.
- Connected Apps, Computer mode, signed-in site sessions, and bot approval settings remain separate controls.
- Repository skills are trusted instructions. Review changes before enabling them in production bots.
- No license has been selected for this repository. The repository owner should choose a license before redistribution.

## Sheep Farm Specialist references

The sheep-specific skills were written as original workflow instructions and informed by the following authoritative and specialist resources. These links are starting points; regional veterinary and legal requirements must be checked before applying protocols.

- MSD Veterinary Manual — Intestinal Diseases in Sheep and Goats: https://www.msdvetmanual.com/digestive-system/intestinal-diseases-in-ruminants/intestinal-diseases-in-sheep-and-goats
- MSD Veterinary Manual — Coccidiosis of Sheep: https://www.merckvetmanual.com/digestive-system/coccidiosis/coccidiosis-of-sheep
- MSD Veterinary Manual — Overview of Gastrointestinal Parasites of Ruminants: https://www.merckvetmanual.com/digestive-system/gastrointestinal-parasites-of-ruminants/overview-of-gastrointestinal-parasites-of-ruminants
- Iowa State University Veterinary Diagnostic Laboratory — Parasitology results in sheep and goats: https://vetmed.iastate.edu/vdl/laboratories/parasitology/ruminants/
- MSD Veterinary Manual — Nutrition of Sheep: https://www.merckvetmanual.com/management-and-nutrition/preventative-health-care-and-husbandry-of-sheep/nutrition-of-sheep
- Montana State University — Sheep Ration Program: https://msusheepration.montana.edu/
- CGIAR / ICARDA — Least Cost Ration Formulation Tool for Sheep: https://repo.mel.cgiar.org/items/586e06c1-2b8a-485c-b377-3c37ded92918
- Utah State University Extension — Body Condition Scoring for Sheep: https://extension.usu.edu/animalhealth/research/body-condition-scoring-for-sheep
- FAO — Improving Small Ruminant Health and Productivity (2026): https://doi.org/10.4060/ce0453en
- Anthropic — Claude Models Overview: https://platform.claude.com/docs/en/models/overview
- Anthropic — Vision Guide: https://platform.claude.com/docs/en/build-with-claude/vision

Image/video handling is environment-dependent: vendor-level image support does not prove that a particular MausBot attachment flow passes images to a bot. Test in the actual bot. If raw video is not accepted, use ordered timestamped frames and verify that those frames are visible to the model.


## Economic Intelligence references

The Economic Intelligence skill contains an in-skill source registry at `skills/economic-intelligence/references/source-registry.md`. It prioritizes primary national data, central banks, and international institutions including the World Bank, IMF, OECD, UN, WTO, ILO, FAO, UNCTAD, and BIS. It also links to academic research discovery services such as NBER, CEPR, RePEc/IDEAS, and Google Scholar. These are starting points only: agents must verify current datasets, publication vintages, definitions, geography, and licensing before citing or using data.

The skill's analytical templates and formula library are original repository materials. They are intended as decision-support guidance, not as a substitute for jurisdiction-specific legal, tax, accounting, veterinary, or regulated financial advice.
