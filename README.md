# Skills

[![skills.sh](https://skills.sh/b/ivanfilhoz/skills)](https://skills.sh/ivanfilhoz/skills)

Personal agent-agnostic skills for use with [skills.sh](https://skills.sh/).

Each skill lives in a top-level folder and contains a `SKILL.md` file with `name` and `description` frontmatter.

## Skills

- [agentsmd](agentsmd/SKILL.md): Create, update, and maintain `AGENTS.md` as the source of truth for repository agent instructions. Prefer native loading and retain a `CLAUDE.md` import only when compatibility requires it.
- [coderabbit-oss](coderabbit-oss/SKILL.md): Follow a CodeRabbit PR review through free-tier cooldowns, batch fixes, discuss disputed findings, and verify review coverage of the final commit.
- [pilot](pilot/SKILL.md): Run a project's management thread, **Pilot**. Route requests to specialists, track decisions by version, and bring verified results back to the user.
- [self-healing](self-healing/SKILL.md): Privately report workflow defects in skills maintained by the current project's author or organization. Send a sanitized reproduction to the coordinator or open a dedicated thread when none exists.

## Usage

Install skills from this repository with:

```sh
npx skills add .
```

List available skills without installing:

```sh
npx skills add . --list
```

## Creating Skills

Create a new skill with:

```sh
npx skills init <skill-name>
```

Then edit `<skill-name>/SKILL.md` to keep the instructions concise, procedural, and agent-agnostic.

## Repository Instructions

`AGENTS.md` is the source of truth for agent guidance in this repository. This repository retains a minimal `CLAUDE.md` import until direct loading is verified for its supported environments. See [Claude compatibility](agentsmd/references/claude-compatibility.md) for prerequisites and fallback options.
