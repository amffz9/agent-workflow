---
name: prompting-haiku-5-5
description: Use when briefing Claude Haiku 5.5 (claude-haiku-5-5) for repository searches, extraction, classification or a bounded coding task, choosing effort or migrating from Haiku 4.5.
---

# Prompting Claude Haiku 5.5

Check the provider and resolved model first. Claude Code requires 2.1.293+
and some providers still map `haiku` to Haiku 4.5.

- Give a short brief with one objective, an explicit search scope and a
  result format. For extraction, distinguish absent data from unreadable data.
  For structured output, validate the schema and check for an empty answer.
- Start at `medium` (the API default). Try `low` for repeated simple tasks
  and `high` for longer work. The API uses effort in place of Haiku 4.5's
  `budget_tokens`. Keep adaptive thinking when combining JSON and tools.
- At lower effort, ask explicitly for the evidence. A coding brief should
  name a meaningful permitted check and require reporting if it could not run.
  Send unclear cross-file decisions back to the parent.

## Example

```
Search tracked files under src and tests for calls to refreshCatalog.
Return one row per call with path, line, and whether it awaits completion.
Use unknown for wrappers you cannot resolve. Report skipped files separately.
Read only. Stop after reporting the evidence.
```

Sources: [Haiku prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5),
[Claude Code model configuration](https://code.claude.com/docs/en/model-config).
