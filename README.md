# agent-workflow

Claude Code skills, in two plugins.

agent-workflow
- planning: decide how much planning a change needs, then write it as a contract implementation can follow.
- delegating-to-subagents: when and how to hand work to other agents, and how to brief them.
- debugging: reproduce, find the real cause, verify; no dismissing failures as flaky or unrelated.
- codex: reviews and second opinions from the codex CLI.
- prompting: per-model brief wording and effort for Claude Fable 5.2, Opus 5.6,
  Sonnet 5.6, Haiku 5.5 and the GPT-6 models in Codex.

Model guidance checked 2026-12-26 against the vendor docs: Anthropic's
[prompting guides](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
(one page per model), [Claude Code model config](https://code.claude.com/docs/en/model-config)
and [subagents](https://code.claude.com/docs/en/sub-agents), and OpenAI's
[Codex models](https://learn.chatgpt.com/docs/models) and
[non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode.md).
Sources live here, not in the skills, so agents don't pay to load them.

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
