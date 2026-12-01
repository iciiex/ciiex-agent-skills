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
