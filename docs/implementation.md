# Implementation Notes

## Behavior

The skill is instruction-driven. It guides agents to inspect relevant repository context, identify ambiguity, ask focused clarification questions, and produce concise Jira-ready tickets.

There is no deterministic script because ticket refinement depends on project context and product decisions rather than a repeatable file operation.

## Agent Package

The repository builds one agent-agnostic skill package. The same `SKILL.md` and command wrapper files are copied to each supported agent skill location:

- Codex: `~/.codex/skills/ticket-refinement`
- Claude Code: `~/.claude/skills/ticket-refinement`
- ForgeCode: `~/.forge/skills/ticket-refinement`

## Command Support

Claude Code and ForgeCode support custom command files, so this repository installs:

- Claude Code: `~/.claude/commands/refine.md`, invoked as `/refine ...`
- ForgeCode: `~/.agents/commands/refine.md`, invoked as `:refine ...`

Codex CLI currently documents built-in slash commands and `/skills`, but not user-defined slash-command prompt files. The Codex install target therefore installs only the skill package. In Codex, use automatic skill triggering or `/skills`.

## Installation

`Taskfile.yml` first builds `dist/ticket-refinement`, then copies only runtime files into the selected agent skill directory:

- `SKILL.md`
- `commands/refine.md`
- `commands/forge-refine.md`

Repository docs and development files are intentionally not installed as part of the skill runtime.
