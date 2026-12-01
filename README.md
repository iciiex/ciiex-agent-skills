# CIIEX Agent Skills

All Agent Skills for the CiieX / MausBot agent workspace.

## Design principles
- Reuse MausBot Connected Apps and existing integrations; avoid duplicate CLIs and credentials.
- Keep skills focused, composable, and independently maintainable.
- Skills teach procedures; they do not grant application permissions.
- Require explicit approval for externally visible or sensitive actions.
- Never store secrets, credentials, or private business data in this repository.

## Executive Assistant
- [Executive Communication](./executive-assistant/executive-communication/SKILL.md): Gmail and Outlook triage, drafting, search, and follow-up.

## Skill format
Each skill lives in its own directory and contains a `SKILL.md` file with YAML frontmatter (`name`, `description`) and operational instructions.
