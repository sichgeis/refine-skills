---
name: refine
description: Refine a raw ticket into a Jira-ready draft
---

Refine the provided ticket, feature request, bug report, or acceptance criteria draft into a concise Jira-ready ticket.

Use the command arguments as the ticket draft. If the arguments are unavailable, infer the draft ticket or request from the text after `refine` in the user's message.

Use the `ticket-refinement` skill. Inspect relevant project context before asking questions when the request names code, services, modules, config, APIs, models, queues, fields, or files. Do not implement the ticket. Produce the output mode the user asks for: clarification questions, Jira comment, refined ticket, or wiki persistence.
