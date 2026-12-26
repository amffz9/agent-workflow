# GPT models in Codex

| Slug | Use for | Start effort |
|---|---|---|
| `gpt-6.2-sol` | Everyday coding, multi-file reviews, synthesis across sources | `low` (the default) |
| `gpt-6.3-astra` | Hard diagnosis, end-to-end changes, demanding reviews | `low`; `medium` across several systems |
| `gpt-6-luna` | One repeatable, bounded task with a clear check | `high` |
| `gpt-6.1-terra` | Screenshots, visual comparison, computer use | `low` (the default) |

Earlier pins (`gpt-6.2-astra`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6-sol`,
`gpt-5.6-luna`) take the same briefs; check their efforts in `/model`. GPT-5.6 Sol and Terra
are retired: use `gpt-6.2-sol` and `gpt-6.1-terra`.

GPT-6 efforts run `low`, `medium`, `high`, `xhigh`, `max`. Ultra fans out to parallel
subagents (not on Luna), and Persistent on 6.3 Astra works through stages on
its own. Use neither for a single review or second opinion. Use Persistent
only when the user asked for it, and name the final artifact, checkpoints,
actions needing approval and stop conditions.

## If you see this, write that

| GPT-6 | Write |
|---|---|
| Asks for clarification or approval instead of proceeding. | Say which decisions it may make on its own assumptions, recording each, and which need confirmation. |
| Stops once a narrow reading is satisfied. | Define done in full (make the change, run it, inspect, fix failures) and say where to stop. |
| Reads strict safety wording as a hard stop. | Grant the loops it may run without asking, such as "run local tests, fix failures from this change, rerun" when you delegate verification. |
| Pauses when the prompt, AGENTS.md and skills conflict. | Name each authorized exception by rule and scope. |
| Follows blanket rules ("always test") literally and over-tests. | Make rules conditional: "database.md for schema changes". No tests for reversible, low-impact edits. |
| Delegates less than would save time. | Say which parts to split and what each returns. |
| Defaults to lists, tables and stock phrases. | Name the format or the exact report fields. |

Keep these in every brief:

- List what is off-limits to read or write: credential stores, `.env`, other
  users' data, anything outside `-C`.
- Name targets exactly. "If a named target doesn't exist, stop and report.
  Don't substitute."
- Give Luna a closed file list, one task and one example of the change.

Delete from older prompts: step-by-step recipes, reminders to test and verify,
"don't keep going" wording, and strict language that marks no real safety line.

## Terra and visual work

- Name the exact screenshots, pages or app surface, and confirm the agent has
  the input and tools.
- State the desired state, the visible evidence of success and the permitted
  actions. A read-only file sandbox does not limit a UI tool, so rule out
  submissions and side effects in a review.
- Ask it to separate visible facts from interpretation and to flag anything it
  cannot read.
