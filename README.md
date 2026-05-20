# Ticket Refinement Skill

This repository is the source of truth for the local `ticket-refinement` Agent Skill.

The skill helps coding agents turn raw tickets, unclear requirements, bug reports, and acceptance criteria drafts into concise Jira-ready tickets after inspecting relevant project context.

## Layout

- `SKILL.md`: agent-agnostic skill manifest and operating instructions.
- `commands/`: command wrappers for agents that support custom commands.
- `docs/`: project documentation for maintainers.
- `Taskfile.yml`: local development tasks.

## Build

Run:

```bash
task build
```

The build task creates:

```text
dist/ticket-refinement
```

Only runtime files are copied into the package.

## Install

Install for all supported agents:

```bash
task install
```

Or install one target:

```bash
task install:codex
task install:claude
task install:forge
```

The install targets copy the skill package into:

```text
~/.codex/skills/ticket-refinement
~/.claude/skills/ticket-refinement
~/.forge/skills/ticket-refinement
```

Claude Code and ForgeCode also get a custom command:

```text
~/.claude/commands/refine.md
~/.agents/commands/refine.md
```

Codex does not currently support custom user slash-command prompt files. Use automatic skill triggering or `/skills` in Codex.

Restart the target agent after installing or changing the skill so the skill manifest is reloaded.

## Verify

Run:

```bash
task verify
```

After installing, verify agent-specific installs with:

```bash
task verify:codex
task verify:claude
task verify:forge
```

## Update Workflow

1. Edit the source files in this repository.
2. Run `task verify`.
3. Run `task install`.
4. Start a new agent session.

The installed skill is a copied directory, so repository changes are not reflected globally until the install task runs again.
