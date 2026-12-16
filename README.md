# agent-workflow

Claude Code skills, in two plugins.

agent-workflow
- planning: decide how much planning a change needs, then write it as a contract implementation can follow.
- delegating-to-subagents: when and how to hand work to other agents, and how to brief them.
- debugging: reproduce, find the real cause, verify; no dismissing failures as flaky or unrelated.
- codex: reviews and second opinions from the codex CLI.
- prompting-*: briefs for Claude Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5,
  GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna, plus earlier pins.

Model guidance checked 2026-12-16. See the delegation skill for model-to-skill
routing and its vendor-guidance.md for sources. Check the active client's
model picker before using a pinned example. Availability depends on the account,
provider and client version.

android
- android-*: Android and Kotlin Multiplatform development, from architecture to testing.

## Install

    /plugin marketplace add amffz9/agent-workflow
    /plugin install agent-workflow@agent-workflow
    /plugin install android@agent-workflow

## Update

Edit the skills under plugins/<plugin>/skills/, commit and push.
On each machine: /plugin marketplace update agent-workflow

## Conventions

- Paths in skills are relative to the project they run in. No drive letters or machine paths.
- Temporary output goes to <scratchpad>/, the agent's session scratch folder.
