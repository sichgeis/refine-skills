---
name: ticket-refinement
description: Use when the user pastes a raw or unclear ticket, Jira issue, feature request, bug report, acceptance criteria draft, meeting notes, or partial clarification answers and wants Codex to inspect relevant project context, identify ambiguities, ask focused clarification questions, and produce a concise refined ticket ready for Jira or planning. This skill is generic across projects in the organisation.
---

# Ticket Refinement

Use this skill when a user wants to turn a raw ticket or rough requirement into a clear implementation-ready ticket. The goal is not to implement the ticket. The goal is to remove ambiguity, document decisions, and produce a short Jira-ready version.

## Required Behavior

- If the ticket names a repository, feature area, service, module, config key, API, model, queue, field, or file, inspect the relevant local project context before asking questions.
- Inspect only the code, tests, docs, and configuration needed to understand existing behavior and likely ownership.
- Prefer concrete findings from the repo over guesses.
- Keep open questions separate from settled decisions.
- Ask questions only when the answer would change implementation, test scope, rollout, user-visible behavior, or ownership.
- Do not implement the ticket unless the user explicitly switches from refinement to implementation.
- If the user asks to persist the result, use the wiki tooling available in the session instead of writing wiki files directly.

## Workflow

1. Read the raw ticket and identify the intended outcome.
2. Inspect relevant local context, starting with directly named files or identifiers.
3. Summarize current behavior in a few concrete bullets.
4. Identify decisions that are unclear or underspecified.
5. Ask focused clarification questions that are specific and answerable.
6. As the user answers, update the draft and convert open questions into decisions.
7. Produce a concise Jira-ready ticket with goal, behavior, rollout/configuration notes, and acceptance criteria.
8. If asked to write to the wiki, use the available wiki skill or tool and report the vault-relative path.

## What To Clarify

Prioritize questions about:

- feature flags and rollout behavior
- disabled/default behavior
- configuration source and default values
- failure and fallback behavior
- edge cases and same-value or no-op cases
- ownership boundaries between components
- data persistence, logging, metrics, and accounting
- backward compatibility
- test expectations
- exact names for flags, env vars, models, queues, fields, APIs, or files

Avoid broad questions like "What should happen?" when code context allows a narrower question. Prefer precise questions such as "Should `fallbackMode=raiseException` skip both fallback stages?"

## Code Inspection Guidance

- Start with files and identifiers directly named in the ticket.
- Use `rg` to find existing flags, config keys, models, fallback paths, tests, and docs.
- Read tests around the relevant behavior before proposing acceptance criteria.
- Identify whether current behavior already partially implements the ticket.
- Note where implementation probably belongs, but do not over-specify internals in the final Jira ticket unless needed to prevent ambiguity.

## Ticket Shape

Use this structure unless the team or user asks for another format:

```markdown
# <TICKET-ID>: <Short Action-Oriented Title>

## Goal

<One short paragraph describing the outcome.>

## Behavior

When <condition>:

1. <Expected step>
2. <Expected step>
3. <Fallback/error/edge-case behavior>

## Configuration / Rollout

- Feature flag: `<flag name>`
- Config/env: `<config name>`
- Default: `<default value>`
- Disabled behavior: <existing behavior or explicit behavior>

## Acceptance Criteria

- <Observable behavior>
- <Important edge case>
- <Backward compatibility requirement>
- <Tests or verification expectation>
```

Skip sections that do not apply. Keep the final ticket short. Do not include long research notes in the Jira-ready section.

## Output Modes

- If the user asks for questions, output only the clarification questions plus a short current-behavior summary.
- If the user asks for a Jira comment, output a concise comment that explains what was inspected and lists the questions or decisions.
- If the user asks for a refined ticket, output the full ticket draft.
- If the user asks to write to the wiki, use the available wiki tooling and report the vault-relative path.

## Style Rules

- Be concrete and functional.
- Prefer behavior over implementation detail in the final ticket.
- Keep implementation notes separate from acceptance criteria.
- Remove duplicate history once a decision is clarified.
- Keep open questions separate from settled decisions.
- Use exact names for flags, config keys, files, APIs, and models once known.
- Mark remaining unknowns explicitly instead of hiding them.
