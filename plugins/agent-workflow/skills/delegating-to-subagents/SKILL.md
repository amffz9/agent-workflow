---
name: "delegating-to-subagents"
description: "Use when about to call the Agent tool, run codex exec, fan work out to parallel or background agents, choose a subagent type, model or worktree isolation, or write a prompt or brief for another agent, including reviews and second opinions, and when a user says to use many agents."
---

# Delegating to subagents

A delegated agent knows only its prompt, its definition and CLAUDE.md/AGENTS.md.
Agents cost 4–15x the tokens of doing the work yourself, so delegate only when a
row below fits. Codex CLI mechanics are in the `codex` skill; sources are in
`vendor-guidance.md`.

## Route

| The work is… | Send it to |
|---|---|
| One known file, one grep, or one build/test run whose output decides your next step | Yourself |
| A search across many files where you need only the conclusion | A read-only scout (haiku/sonnet). Re-read only the citations your decision rests on. |
| A well-specified edit with a closed set of files | An implementer (sonnet) with an `owns:` list |
| One type-connected change, or edits whose files overlap | One agent |
| Edits with disjoint files | Parallel agents, each with `owns:`, launched in one message and backgrounded |
| Work that needs most of this conversation | A fork, or yourself |
| An independent review or second opinion | A different model: `codex`, read-only. An opus reviewer if codex is unavailable. |
| A decision that belongs to the user | The user |

- **Prefer a matching custom agent in `.claude/agents/`.** Its definition sets
  defaults for model, effort, tools and report format. Check the actual model
  in `/tasks` when it matters. Provider mappings and overrides can change it.
- **Resolve aliases before briefing.** On current Claude Code with the
  Anthropic API, `opus`, `sonnet` and `haiku` normally select their 5.5 models.
  Other providers may select older versions. `fable` normally selects 5.2,
  but Claude apps gateway sessions can select Fable 5. Pin a supported provider
  ID for reproducible runs.
- **Choose a supported effort per task.** Set `effort:` in reusable definitions
  for a stable starting point. Claude Code 2.1.292+ also supports per-call
  effort for non-fork agents. Check `CLAUDE_CODE_EFFORT_LEVEL` for overrides.
- **Use Haiku for extraction and Sonnet for bounded implementation.** Give a
  completion condition and require evidence for any verification claim.
  Use Opus for complex coding and consider Fable for difficult investigations
  or extended work where Opus falls short. Keep connected changes together.
- **Compare total cost per successful task** using your own evaluations.
  Recheck effort when models change. Explicitly bound any nested delegation,
  especially when a reviewer must give an independent opinion.
- **"Use as many agents as you want" is permission, not a target.** Opus models
  over-delegate.
- **Run in parallel only when** no agent needs another's output, no two write
  the same file, and nobody runs state-changing git on a checkout another live
  agent is reading.

## Worktree isolation

`isolation: "worktree"` branches from `origin/HEAD` (from local HEAD with
`worktree.baseRef: "head"`) and checks out tracked files only. Uncommitted work
and gitignored files (`.env`, `node_modules`) don't carry over;
`.worktreeinclude` copies gitignored files.

- If the task depends on your branch or uncommitted work, don't isolate. Use the
  shared checkout with disjoint `owns:`, or brief the agent to
  `git checkout <sha>` if the work is committed.
- If you isolate, put the setup step in the brief and ask for the worktree path.
  You apply its diff.

## Write the brief

1. **Goal.** One sentence of outcome plus why it matters, so the agent can handle
   cases you didn't foresee.
2. **Evidence.** Paths, `path:line`, error text, decisions made, what's ruled
   out. Label hypotheses as hypotheses.
3. **Scope.** The `owns:` files, what's off-limits, and what to do when it needs
   something outside (`blocked: needs X`).
4. **Done when.** Observable criteria, and which checks the agent runs versus
   you.
5. **Return.** The fields you'll act on. Large output goes to a file; return the
   path.

For a custom agent, the definition already supplies the contract and report
format: write parts 1–4, and add fields as "In addition to your normal report: …".

Load the prompting skill for the model that will run the brief:

| Model | Skill |
|---|---|
| `claude-fable-5-2` | `prompting-fable-5-2` |
| `claude-opus-5-5` | `prompting-opus-5-5` |
| `claude-sonnet-5-5` | `prompting-sonnet-5-5` |
| `claude-haiku-5-5` | `prompting-haiku-5-5` |
| `claude-opus-5` | `prompting-opus-5` |
| `claude-sonnet-5` | `prompting-sonnet-5` |
| `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-6-luna` | `prompting-gpt-6-sol-luna` |
| `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6-astra` | `prompting-gpt-6-astra` |
| `gpt-6.1-terra` | `prompting-gpt-6-1-terra` |
| `gpt-5.6-*` (legacy) | `prompting-gpt-5-6` |

For an unlisted model, use the general brief above and check its vendor guide.

For any model, give each directive its reason, in plain case, with no CRITICAL
or ALL-CAPS.

## Reviewer briefs

- **Ask for every finding,** each with severity (blocker / should-fix / nit),
  confidence, `file:line` and a concrete failure scenario, and filter afterwards.
  "Only high-severity" makes reviewers withhold findings.
- **Keep the reviewer independent.** Have it derive behaviour from source before
  reading the author's claim, and give that claim as a hypothesis to falsify, or
  withhold it.

## Briefing codex

- **Precedence:** reference applicable project rules directly. Spell out
  specific authorized exceptions and preserve sandbox and operator limits.
- **Read-only sandbox:** tests, typecheckers and caches write files, so say
  "reason from source; do not run tests or builds" and run them yourself.
- **Implementation:** give the full definition of done, a stop point, and the
  loops it may run without asking. GPT-6 models need permission to act; GPT-5.6
  needs hard boundaries.
- **No upfront plan:** `-o` keeps only the final message.
- **Output order:** findings by severity with `file:line`, then open questions,
  summary last.

## When results return

1. Check the claims that matter against the code they cite.
2. Check changes stayed inside `owns:` with `git status` or the diff.
3. Follow up with SendMessage to the same agent, which keeps its context.
4. An Opus 5.5 agent can return a status report with work still open. If
   done-when isn't met and no blocker is named, send the open items back. Stop
   after two or three nudges and look at the run yourself.
