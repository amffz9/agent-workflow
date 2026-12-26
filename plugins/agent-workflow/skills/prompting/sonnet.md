# Claude Sonnet 5.6 (and 5.5, 5 pins)

For well-scoped implementation, tests and scouting. Send harder or more open
work to Opus 5.6 or Fable 5.2. Effort runs `low` to `max`, default `medium`.
Lower levels check their work less; `low` is the cheap option. Try `max` last:
it can spend its whole output budget thinking and return nothing.

## If you see this, write that

| Sonnet 5.6 | Write |
|---|---|
| Stops to ask questions. | "Finish the whole task before you reply. If a detail is unclear, choose the most sensible option, keep going and say what you chose. Stop only before a risky or hard-to-undo step the user hasn't approved." It will guess more. |
| Makes changes or sends messages nobody asked for. | Add after the line above: "Make the smallest change that fully does what was asked. If asked a question, answer without changing anything. If another change or a message to someone else would help, suggest it instead of doing it." |
| Makes many tool calls before saying anything. | "Before you start, say in a sentence or two what you plan to do." |
| Leaves important details out of its report. | "Mention every change you made and anything that failed, that you assumed, or that you didn't read or test. State as fact only what your tool results show." |
| Searches the web for too long, to context overflow at `max`. | Lower effort, or: "Run only a few searches at a time and write your answer once each part has a good source." |
| Stops searching too early on hard questions. | Raise effort and remove time limits from the prompt. |
| Drops a format or persona rule when the user pushes back. | Put the rule in the system prompt and say it holds for the whole conversation. |
| Follows formatting rules so closely that lists or citations vanish. | Recheck old rules such as "no markup". Add: "This rule is about the text the user reads. Still cite documents." |

Carried over from Sonnet 5.5 and 5:

| Sonnet | Write |
|---|---|
| Won't extend an instruction to similar items. | Name the full scope: "every handler in these files, not just the first". |
| Reports code done without a check that exercises it, mostly at `low`. | Require a real check (tests, typecheck, build) and its output before "done". Syntax-only checks don't count. If no check can run, say which and why; no sudo. |
| Adds tests, docs and files you didn't ask for; at `xhigh`/`max` starts its own review rounds. | Run routine work at `high` or below. "When checks pass, stop and report. List suggested extras instead of doing them." |
| Starts building when you wanted ideas. | Ask for a plan and say not to build until told. |
