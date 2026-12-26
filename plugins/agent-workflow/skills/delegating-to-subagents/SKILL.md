---
name: "delegating-to-subagents"
description: "Use when about to call the Agent tool, run codex exec, fan work out to parallel or background agents, choose a subagent type, model or worktree isolation, or write a prompt or brief for another agent, including reviews and second opinions, and when a user says to use many agents."
---

# Delegating to subagents

A non-fork agent knows only its prompt, its definition and CLAUDE.md/AGENTS.md,
and only its final message comes back. Agents cost 4–15x the tokens of doing the
work yourself, so delegate only when a row below fits.

## Route

| The work is… | Send it to |
|---|---|
| One known file, one grep, or one build/test run whose output decides your next step | Yourself |
| A search across many files where you need only the conclusion | A read-only scout (haiku or sonnet). Re-read the citations your decision rests on. |
| A well-specified edit with a closed set of files | An implementer (sonnet) with an `owns:` list |
| One type-connected change, or edits whose files overlap | One agent |
| Edits with disjoint files | Parallel agents, each with `owns:`, launched in one message and backgrounded |
| Complex coding | opus. fable only for hard investigations or long work where opus falls short. |
| Work that needs most of this conversation | A fork, or yourself |
| An independent review or second opinion | A different model through the `codex` skill, read-only. An opus reviewer if codex is unavailable. |
| A decision that belongs to the user | The user |

- **Prefer a matching custom agent in `.claude/agents/`.** Its definition sets
  model, effort, tools and report format.
- **Set effort per task:** `effort:` in a definition, or per call for non-fork
  agents. `CLAUDE_CODE_EFFORT_LEVEL` overrides both.
- **"Use as many agents as you want" is permission, not a target.** Opus models
  over-delegate. Bound nested delegation, above all for a reviewer whose
  opinion must be its own.
- **Run in parallel only when** no agent needs another's output, no two write
  the same file, and nobody runs state-changing git on a checkout another live
  agent is reading.

## Worktree isolation

`isolation: "worktree"` by default branches from the default branch, not your
HEAD, and checks out tracked files only. Uncommitted work and gitignored files (`.env`,
`node_modules`) don't carry over.

- If the task depends on your branch or uncommitted work, don't isolate. Use the
  shared checkout with disjoint `owns:`. If the work is committed, you can
  isolate and have the agent `git checkout <sha>` inside its worktree.
- If you isolate, put the setup step in the brief and ask for the worktree path.
  You apply its diff.

## Write the brief

1. **Goal.** One sentence of outcome plus why it matters, so the agent can handle
   cases you didn't foresee.
2. **Evidence.** Paths, `path:line`, error text, decisions made, what's ruled
   out. Label hypotheses as hypotheses.
3. **Scope.** The `owns:` files, what's off-limits, that existing edits must be
   preserved, and what to do when it needs something outside
   (`blocked: needs X`).
4. **Done when.** Observable criteria, and which checks the agent runs versus
   you.
5. **Return.** The fields you'll act on. Large output goes to a file; return the
   path.

A custom agent's definition already supplies the report format: write parts
1–4 and add fields as "In addition to your normal report: …".

Then load the `prompting` skill and read its file for the model that will run
the brief.

## Reviewer briefs

- **Ask for every finding,** each with severity (blocker / should-fix / nit),
  confidence, `file:line` and a concrete failure scenario. Filter afterwards.
- **Keep the reviewer independent.** Have it derive behaviour from source before
  reading the author's claim. Give that claim as a hypothesis to falsify, or
  withhold it.

## When results return

1. Check the claims that matter against the code they cite.
2. Check changes stayed inside `owns:` with `git status` or the diff.
3. Follow up with SendMessage to the same agent, which keeps its context.
4. If done-when isn't met and no blocker is named, send the open items back.
   After two or three nudges, look at the run yourself.
