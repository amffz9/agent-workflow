---
name: prompting-fable-5-2
description: Use when briefing Claude Fable 5.2 (claude-fable-5-2) for difficult investigations, architecture decisions or long coding tasks, selecting effort, or recovering from a partial result.
---

# Prompting Claude Fable 5.2

Confirm the resolved model. Claude Code requires 2.1.321+ for Fable 5.2.
The `fable` alias can still select Fable 5 through the Claude apps gateway.
Use the provider's exact ID where available. See `delegating-to-subagents`
for the other Claude models.

- Give the outcome, relevant evidence, ownership and observable finish line.
  Leave room to investigate competing explanations. Preserve other edits.
- Spell out which local actions are approved and which require confirmation.
  Ask for a specific blocker if work stops. A progress update should identify
  unresolved work while the agent continues with permitted steps.
- Claude Code defaults to `medium` for Fable 5.2. The Claude API defaults to
  `high`. Compare both on difficult work. At lower levels, request completion
  through the final check. Recalibrate after moving from Fable 5.1 or Opus.
- Specify where a subagent may help and who integrates its results. For an
  independent review, ask for direct analysis and no further delegation.

## Example

```
Find why a late refresh can replace newer metadata. Trace publication and
cancellation, including reconnects. Test the strongest competing explanation.
You own the cache package and its tests. You can run focused tests and fix
failures there. Keep the public API unchanged and leave other edits intact.
Finish when the regression fails on the old behavior and passes on the fix,
or report the concrete obstacle. Return the interleaving, changed files,
checks and remaining uncertainty.
```

Sources: [Fable prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2),
[Claude Code model configuration](https://code.claude.com/docs/en/model-config).
