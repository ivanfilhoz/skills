---
name: agentsmd
description: Create, update, or consolidate repository agent instructions in AGENTS.md using progressive disclosure. Use for AGENTS.md or CLAUDE.md maintenance. Suggest edits in third-party projects unless the user specifically requests them. Report every change.
---

# AGENTS.md Maintainer

## Goal

Create and maintain a small, accurate `AGENTS.md` that helps agents work in the current repository without wasting instruction budget. Treat `AGENTS.md` as the source of truth for agent instructions. Prefer direct loading; use agent-specific proxies only when compatibility requires them.

This workflow follows the AGENTS.md guidance from https://www.aihero.dev/a-complete-guide-to-agents-md: keep the root file small, avoid stale structure dumps, move narrower rules into progressively disclosed files, and include only guidance that is relevant often enough to justify loading on every session.

## Before editing

Identify the project receiving the change. For a contribution, use the upstream project targeted by the fix or PR. Use the user's description and, when needed, inspect Git remotes or fork metadata. A local checkout, push access, or a fork under the user's account does not establish ownership of the upstream project.

- For a project the user owns, personally or through their organization, make proactive updates when there is a concrete instruction worth recording.
- For third-party projects or uncertain ownership, continue the original task with the instruction files as they are. Suggest a specific improvement in chat when useful. Only edit if the user explicitly requests that instruction change for this project or accepts the suggestion. A standing request to keep instructions current does not authorize an upstream edit.
- Apply this decision before creating, editing, moving, or deleting root or nested instruction files, including proxies and linked guidance. For every authorized change, tell the user which files you intend to change and why before editing.

## Workflow

1. Inspect the repo before writing instructions.
   - Read any existing `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`, Gemini/Cline/Roo/OpenCode instruction files, and obvious docs that already describe build, test, style, and architecture.
   - Check package manifests and config files before naming tools or commands. Do not invent commands.

2. Decide what belongs in the root `AGENTS.md`.
   - Include a one-sentence project description.
   - Include the package manager or primary build tool only when it is not obvious or when using the wrong one would be costly.
   - Include non-standard build, test, typecheck, lint, or generation commands that agents commonly need.
   - Include repo-wide constraints that apply to nearly every task.
   - Exclude long style guides, obvious advice, volatile file maps, and language-specific details that only apply sometimes.

3. Use progressive disclosure for the rest.
   - Move narrow guidance into existing docs when a good home exists.
   - Otherwise create small, named markdown files such as `docs/agents/typescript.md`, `docs/agents/testing.md`, or package-level `AGENTS.md` files.
   - Link from root `AGENTS.md` with calm, discoverable phrasing such as `For TypeScript conventions, see docs/agents/typescript.md.`
   - In monorepos, keep the root file focused on workspace navigation and shared tooling, then place package-specific details in package-level `AGENTS.md` files.

4. Resolve existing instruction files carefully.
   - If instructions conflict and the correct choice is not obvious from code, ask the user which version to keep.
   - Preserve useful Claude/Cursor/Gemini/etc. guidance by migrating it into `AGENTS.md` or progressively disclosed docs before replacing proxy files.
   - Remove redundant, vague, or overly obvious instructions instead of moving clutter elsewhere.

5. Decide whether Claude compatibility needs a proxy.
   - Read [Claude compatibility](references/claude-compatibility.md) when creating, migrating, or removing Claude instruction files.
   - Prefer `AGENTS.md` alone when direct loading is supported in the project's intended environments. Do not create `CLAUDE.md` unconditionally or assume the current machine represents every contributor.
   - Remove a known proxy only after checking loading prerequisites. Recognize both a bare `@AGENTS.md` import and the legacy import followed by the source-of-truth reminder as proxies.
   - Read any other `CLAUDE.md` in full and migrate useful shared guidance before removal. Preserve Claude-specific instructions when still needed. Do not delete ancestor or personal instruction files to enable fallback.
   - When compatibility is required or uncertain, retain an existing working import. For a new compatibility proxy, use a plain `CLAUDE.md` containing `@AGENTS.md` on its own line, outside a code block. A prose pointer alone does not import instructions.

6. Verify the result.
   - Re-read the final files for contradictions, broken links, stale paths, and commands that do not exist.
   - If you added or changed commands, run the smallest relevant verification command when practical.
   - Before finalizing proxy removal, verify direct loading in a fresh Claude Code session. File presence and version checks alone do not prove loading. If verification fails or cannot run, preserve or restore the import unless the project explicitly excludes the unverified environments from support. Report the verification result and any support limitation.
   - Review the diff and report every instruction file you changed in the final response. Give its path and describe what you added, revised, moved, or removed and why, including changes made alongside an unrelated fix. Distinguish suggestions from edits.

## Root AGENTS.md Shape

Use this shape unless the repository clearly calls for another concise structure:

```md
# Repository Guidelines

This repository is ...

## Tooling

- Use ...
- Run ...

## Working Conventions

- ...

## Further Guidance

- For ..., see ...
```

Keep the file short enough that an agent can read it on every session without distraction. Prefer accurate and minimal over comprehensive.
