---
name: "prompting-gpt-6-sol-luna"
description: Use when writing prompts or codex exec briefs for GPT-6.2 Sol (gpt-6.2-sol), GPT-6 Luna (gpt-6-luna), or earlier gpt-6.1-sol and gpt-6-sol pins, choosing effort or migrating older Sol prompts.
---

# Prompting GPT-6.2 Sol and GPT-6 Luna

Use Sol for everyday coding, multi-file reviews and synthesis across sources.
Give Luna a repeatable transformation with an example and a closed file list.
For ambiguous, difficult investigations see `prompting-gpt-6-astra`. For
visual tasks see `prompting-gpt-6-1-terra`. CLI details are in `codex`.

## What to write

| GPT-6 family tendency | Write this |
|---|---|
| Asks for clarification and approval where older models proceeded. | Say which decisions it may make on its own assumptions (recording each) and which need confirmation. Do the reversible work first so approval is the last step. |
| Follows AGENTS.md and skills closely; conflicts make it pause. | Identify any authorized exception by rule and scope. Preserve applicable project and sandbox constraints. |
| Tends toward lists, tables and stock phrases. | Name the format or exact report fields. One format line is usually enough; Sol and Luna already write short and plain. |
| Over-tests small changes. | No new tests for reversible, low-impact edits; rerun only after new changes or failures. |
| Delegates less than would save time. | Say which parts to split and what each returns. |

Keep these, because each guards an irreversible action at the cost of one line:

- Name targets exactly. If a named target doesn't exist, stop and report rather
  than substitute another.
- List what's off-limits: credential stores, `.env` files, other users' data,
  anything outside `-C`.
- Require evidence for verification claims: the command and its output, or
  "not verified".

Replace old anti-persistence wording ("don't keep going") with a full definition
of done, the loops it may run without asking, and a stop point.

## Settings

- Start GPT-6.2 Sol at the effort selected by the client. For repeatable
  comparisons, pin the level explicitly after checking the picker. Example:
  `-m gpt-6.2-sol -c model_reasoning_effort="low"`.
- For Luna, try `-m gpt-6-luna -c model_reasoning_effort="high"`.
  Luna supports up to Max. Compare on representative tasks.
- Existing `gpt-6.1-sol` and `gpt-6-sol` pins can use these brief patterns.
  Check each pin's available levels and rerun the same acceptance cases when
  migrating. API settings and availability can differ from Codex.

## Example: 6.2 Sol review (`codex exec -s read-only`)

```
Goal: find defects in the uncommitted change to src/billing/periods.py. The
refactor was labelled "no behaviour change", so any difference in which events
land in which billing period is a defect.

Derive how aggregate.monthly_usage bounded a period before the change, then
compare Period.contains against it, including both boundaries and timezones.
If something is ambiguous, pick the most plausible reading, note it as an
assumption, and keep going. Reason from source; don't run tests.

Output: every finding, most severe first, with severity, confidence, file:line
and an input that goes wrong. Then assumptions, then open questions. Mark
anything unconfirmed "not verified".
```

## Example: Luna implementation (`codex exec -s workspace-write`)

```
Goal: rename userId to accountId in packages/api/src/routes/accounts.ts and
accounts.test.ts: types, object keys, destructuring, req.params reads and
fixtures.

Edit only those two files. Don't run git or read .env or credential files. If
a change needs another file, list it with the reason instead of editing it.

Finish when both files use accountId consistently in the specified scope.
Leave tests and typechecks to the parent agent.

Report the files changed, any remaining occurrences with reasons, and the
focused test command for the parent to run.
```

Source: [Codex models](https://learn.chatgpt.com/docs/models).
