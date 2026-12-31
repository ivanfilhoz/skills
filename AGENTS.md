# Repository Guidelines

This repository is a personal skills collection using the skills.sh `SKILL.md` format.

## Tooling

- Each skill lives in a top-level folder named after the skill and contains a `SKILL.md` file with `name` and `description` frontmatter.
- Use `npx skills init <skill-name>` when creating new skills if network access is available, then edit the generated `SKILL.md`.
- When adding or renaming a skill, update the catalog in `README.md` and verify discovery with `npx skills add . --list`.
- To publish or refresh a skill on skills.sh after merging to `main`, install it from GitHub with `npx skills add ivanfilhoz/skills --skill <skill-name> -g`. Verify the installed copy against the merged source and check the public listing.

## Working Conventions

- Keep skills agent-agnostic unless the user explicitly asks for agent-specific metadata or integrations.
- When adapting a private workflow for publication, use fictional examples and keep project-specific names, thread links, local paths, and operational records out of the skill.
- Prefer concise procedural guidance over broad advice, and use progressively disclosed references only when a skill needs more detail.
- Keep this `AGENTS.md` file as the source of truth for repository instructions.
- Maintain skill sources in their top-level folders; installed copies are not the editing source.
- Prefer direct `AGENTS.md` loading. Before adding or removing Claude compatibility files, follow `agentsmd/references/claude-compatibility.md`.
- Retain this repository's minimal `CLAUDE.md` import until direct loading is verified for its supported environments.
