---
name: prompting
description: Use when writing a prompt, subagent or codex exec brief, system prompt, AGENTS.md or agent definition that another model will run (Claude Fable, Opus, Sonnet, Haiku; GPT Astra, Sol, Terra, Luna), when choosing its effort, or when a run stops early, over-asks, overreaches or claims unverified results.
---

# Prompting other models

Read only the file for the model that will run the prompt. Brief structure is
in `delegating-to-subagents`; codex CLI mechanics are in `codex`.

| Model (current ID) | File | Start effort |
|---|---|---|
| Claude Opus 5.6 (`claude-opus-5-6`), 5.5 and 5 pins | `opus.md` | `medium` (Opus 5: `high`) |
| Claude Sonnet 5.6 (`claude-sonnet-5-6`), 5.5 and 5 pins | `sonnet.md` | `medium` |
| Claude Fable 5.2 (`claude-fable-5-2`) | `fable.md` | `medium` |
| Claude Haiku 5.5 (`claude-haiku-5-5`) | `haiku.md` | `medium` |
| GPT-6.3 Astra, 6.2 Sol, 6.1 Terra, 6 Luna, earlier GPT pins | `gpt.md` | see file |

Cloud providers and gateways can map `opus`, `sonnet`, `haiku` and `fable` to
older models; check `/tasks` when it matters. For an unlisted model, use the
rules below.

## Every model

- Add a line from a model file only for a behavior you observed or expect.
  Each one costs tokens and can overcorrect.
- Give the outcome and why it matters, the scope, and an observable finish line.
- Give each instruction its reason, in plain case. No CRITICAL, no ALL-CAPS.
- Use the verb you mean: "change X", or "recommend, don't edit".
- Require evidence for verification claims: the command and its output, or
  "not verified".
- For reviews, ask for every finding with severity and confidence, then filter
  yourself. "Only high-severity" makes models withhold findings.
- Change effort to change depth. Prompt lines asking for more or less thinking
  work poorly. Use `xhigh` or `max` only where you measured a gain.
- Don't ask a model to write out its reasoning in the reply. Current Claude
  models can refuse that (`reasoning_extraction`); read thinking summaries.
