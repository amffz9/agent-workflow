---
name: "codex"
description: 'Delegate a review, analysis, or (with approval) an implementation to the codex CLI. Use when a plan, design doc, diff, or implementation needs a second opinion from an independent model, or when a well-specified implementation should be executed by a stricter instruction-follower. Triggers: "run it by codex", "get codex to review", "second opinion on this plan", "adversarial review", "have codex check", "have codex implement".'
---

# Delegating to codex

`codex exec` runs the codex CLI non-interactively. Delegate judgment or
execution, not facts: anything directly checkable is cheaper to check yourself.

The example uses Bash syntax, including on Windows. Run from the project
root. Set `SCRATCHPAD` to the existing session scratch folder in that shell.
Keep the output and log outside the reviewed files.

| Mode | Sandbox | Model | Needs approval? |
|---|---|---|---|
| Review / analysis | `-s read-only` | `gpt-6.2-sol` for routine work, `gpt-6.3-astra` for difficult reviews | No |
| Implementation | `-s workspace-write` | `gpt-6-luna` for precise edits, `gpt-6.2-sol` for broader changes | Yes, ask first |

## Models and effort

Confirm `command -v codex` finds the CLI in this shell. If unavailable,
report that before attempting delegation. Check `codex --version` and
the interactive `/model` picker for the same
account and workspace that will run the brief. For an offline hint, read only
`slug`, `visibility`, `default_reasoning_level` and `supported_reasoning_levels`
from `models` in the UTF-8 `models_cache.json` under Codex home (normally
`~/.codex`). A stale or hidden entry cannot establish access. Honor a requested
pin. If unavailable, report the mismatch before substituting another model.

| Current Codex slug | Suggested start | Work | Prompting skill |
|---|---|---|---|
| `gpt-6.2-sol` | Client default | Everyday coding and reviews across files | `prompting-gpt-6-sol-luna` |
| `gpt-6.3-astra` | `low` | Difficult diagnosis, end-to-end changes and demanding reviews | `prompting-gpt-6-astra` |
| `gpt-6.1-terra` | Client default | Visual analysis and computer use (CLI 0.159.0+) | `prompting-gpt-6-1-terra` |
| `gpt-6-luna` | `high` | Bounded, repeatable work with clear checks | `prompting-gpt-6-sol-luna` |

Examples pin effort for repeatability. Confirm the level for the selected
slug first. Adjust using representative tasks and observed usage. API prices
and subscription limits vary independently. See [Codex models](https://learn.chatgpt.com/docs/models).

```sh
-m gpt-6.2-sol   -c model_reasoning_effort="low"   # routine review
-m gpt-6.3-astra -c model_reasoning_effort="medium" # difficult review
-m gpt-6.1-terra -c model_reasoning_effort="low"   # visual analysis
-m gpt-6-luna    -c model_reasoning_effort="high"  # focused edit
```

Use ordinary efforts for one reviewer. Ultra can initiate parallel work and
Luna tops out at Max. Persistent on 6.3 Astra is for explicitly requested
multi-stage autonomy. Check mode availability separately and retain the same
scope, sandbox and approval rules.

## The command

```sh
codex exec -s read-only -C . \
  -m gpt-6.2-sol -c model_reasoning_effort="low" \
  -o "${SCRATCHPAD:?Set SCRATCHPAD}/codex-review.md" \
  "$(cat <<'PROMPT'
<the brief>
PROMPT
)" < /dev/null > "$SCRATCHPAD/run.log" 2>&1
```

| Flag | Why |
|---|---|
| `-s read-only` | Reads the repo, never writes. Required for review work. |
| `-C .` | The project root, so relative paths in the brief resolve. |
| `-o <file>` | Writes only the final message; read that, not the event stream. |
| `< /dev/null` | Stops piped stdin being appended to the prompt. |

- **Always `run_in_background: true`.** Foreground Bash caps at 600s; a
  background call has no timeout and notifies you on completion.
- **Stop a run with `TaskStop`.** On Linux never `pkill -f "codex exec"`: it
  matches your own wrapper shell and kills the run you launched. With
  `taskkill`, target `/PID`, never a name pattern.
- "Reading additional input from stdin..." always prints; it isn't a hang.

## Writing the brief

1. **The artifact:** path, and that codex should read it plus the code it
   describes.
2. **The question:** "is this implementation-ready", not "what do you think".
3. **The bar:** what counts as a finding, what's out of scope, what done is.
4. **Severity labels,** so findings arrive ranked.
5. **file:line for every claim,** which makes fabricated findings visible.
6. **Read-only:** no files changed, no tests run.

Use the guide in the model table. Earlier Sol and Astra pins use their
respective family guides. Load `prompting-gpt-5-6` only for an explicitly
selected, available GPT-5.6 model.

## After it returns

Findings are input, not verdict. Read the cited code before acting; a reviewer
without project history flags things already settled. Tell the user what
survived verification and what didn't, with reasons.

## Implementation mode

A second agent editing the working tree: **ask before the first one in a
session** and say what codex may write. Use the command above with
`-s workspace-write -m gpt-6-luna -c model_reasoning_effort="high"` and
`-o "$SCRATCHPAD/codex-impl.md"`.

Good fit: a written plan, acceptance criteria, a mechanical migration across
many sites. Poor fit: exploratory work, a moving design, or judgment calls the
spec doesn't contain.

- **Name the project invariants the tests will trip on.** The usual failure is a
  test asserting something a project rule deliberately forbids, which looks
  like an implementation bug. Put each such rule in the brief with an example,
  and say not to "fix" it by editing src/.
- **Verification stays with you.** Tell codex not to run tests, typechecks or
  git; run them yourself and read the diff. A self-reported "all tests pass" is
  not evidence.

## Other subcommands

- `codex exec review`: diff-oriented review of the current repository.
- `codex exec resume --last`: continue the previous session without re-briefing.
- `codex exec --output-schema <file>`: JSON-shaped response for machine reading.

## Safety

- Never `--dangerously-bypass-approvals-and-sandbox` or `-s danger-full-access`;
  `workspace-write` only for an approved implementation.
- Whatever the brief points codex at leaves the machine. Don't point it at
  secrets.
