---
name: "codex"
description: 'Delegate a review, analysis, or (with approval) an implementation to the codex CLI. Use when a plan, design doc, diff, or implementation needs a second opinion from an independent model, or when a well-specified implementation should be executed by a stricter instruction-follower. Triggers: "run it by codex", "get codex to review", "second opinion on this plan", "adversarial review", "have codex check", "have codex implement".'
---

# Delegating to codex

`codex exec` runs the codex CLI non-interactively. Delegate judgment or
execution, not facts: anything directly checkable is cheaper to check yourself.

| Mode | Sandbox | Model | Ask the user first? |
|---|---|---|---|
| Review / analysis | `-s read-only` | `gpt-6.2-sol`; `gpt-6.3-astra` for hard reviews | No |
| Implementation | `-s workspace-write` | `gpt-6-luna` for precise edits; `gpt-6.2-sol` for broader ones | Yes |

Honor a requested model. If `codex --version` fails or the model is missing
from `/model`, say so before substituting. Model choice, effort and brief
wording are in the `prompting` skill's `gpt.md`.

## The command

Bash syntax, run from the project root. `SCRATCHPAD` is the session scratch
folder. Name the output and log per run so runs don't overwrite each other. If
the bash shim fails on Windows, run the same flags from PowerShell and read the
brief from a file, so nothing in it is expanded.

```sh
codex exec -s read-only -C . \
  -m gpt-6.2-sol -c model_reasoning_effort="low" \
  -o "${SCRATCHPAD:?Set SCRATCHPAD}/codex-review.md" \
  "$(cat <<'PROMPT'
<the brief>
PROMPT
)" < /dev/null > "$SCRATCHPAD/run.log" 2>&1
```

| Part | Why |
|---|---|
| `-s read-only` | Reads the repo, never writes. Required for review work. |
| `-C .` | The project root, so relative paths in the brief resolve. |
| `-m`, `-c model_reasoning_effort=` | Pinned so the run is repeatable. Starting efforts are in `gpt.md`. |
| `-o <file>` | Writes only the final message. Read that, not the event stream. |
| `< /dev/null` | Stops piped stdin being appended to the prompt. |

- **Always `run_in_background: true`.** Foreground Bash caps at 600s; a
  background call has no timeout and notifies you on completion.
- **Stop a run with `TaskStop`.** Never kill by name pattern (`pkill -f`,
  `taskkill /IM`): it also kills your own shell or unrelated runs.
- "Reading additional input from stdin..." always prints. It isn't a hang.

## The brief

1. **The artifact:** its path, and that codex should read it plus the code it
   describes.
2. **The question:** "is this implementation-ready", not "what do you think".
3. **The bar:** what counts as a finding, what's out of scope, what done is.
4. **Output order:** findings first by severity, each with `file:line`, then
   open questions, summary last.
5. **Read-only:** "reason from source; do not run tests or builds", because
   tests, typecheckers and caches write files.

Don't ask for an upfront plan: `-o` keeps only the final message, and plan
requests can make Codex models stop early.

## After it returns

Findings are input, not verdict. Read the cited code before acting; a reviewer
without project history flags things already settled. Tell the user what
survived verification and what didn't, with reasons.

## Implementation mode

A second agent editing the working tree: **ask before the first one in a
session** and say what codex may write. Use the command above with
`-s workspace-write -m gpt-6-luna -c model_reasoning_effort="high"` and its
own `-o` file.

Good fit: a written plan, acceptance criteria, a mechanical migration across
many sites. Poor fit: exploratory work, a moving design, or judgment calls the
spec doesn't contain.

- **Give the full definition of done, a stop point and the loops it may run
  without asking.** GPT-6 models need permission to act.
- **Name the project invariants the tests will trip on.** The usual failure is a
  test asserting something a project rule deliberately forbids, which looks
  like an implementation bug. Put each rule in the brief with an example, and
  say not to "fix" it by editing src/.
- **Verification stays with you.** Tell codex not to run tests, typechecks or
  git. Run them yourself and read the diff. A self-reported "all tests pass" is
  not evidence.

## Other subcommands

- `codex exec review`: diff-oriented review of the current repository.
- `codex exec resume --last`: continue the previous session without re-briefing.
- `codex exec --output-schema <file>`: JSON-shaped response for machine reading.

## Safety

- Never `--dangerously-bypass-approvals-and-sandbox` or `-s danger-full-access`.
  `workspace-write` only for an approved implementation.
- Whatever the brief points codex at leaves the machine. Don't point it at
  secrets.
