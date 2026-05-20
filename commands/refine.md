Refine the provided ticket, feature request, bug report, or acceptance criteria draft into a concise Jira-ready ticket.

The user invoked `/refine` with this content:

```text
$ARGUMENTS
```

If `$ARGUMENTS` was not expanded by this agent, infer the draft ticket or request from the text after `/refine` in the user's message.

Use the `ticket-refinement` skill. Inspect relevant project context before asking questions when the request names code, services, modules, config, APIs, models, queues, fields, or files. Do not implement the ticket. Produce the output mode the user asks for: clarification questions, Jira comment, refined ticket, or wiki persistence.
