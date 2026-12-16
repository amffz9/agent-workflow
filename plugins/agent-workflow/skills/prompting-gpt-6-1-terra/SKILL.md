---
name: prompting-gpt-6-1-terra
description: Use when writing a Codex brief for GPT-6.1 Terra (gpt-6.1-terra), especially visual comparison, screen inspection, computer use and writing based on visual evidence.
---

# Prompting GPT-6.1 Terra

Confirm Codex CLI 0.159.0 or later and check `/model` for the account's
available efforts. Start with the client default. For a pinned example see
`codex`. GPT-5.6 Terra has its own legacy guide.

- Identify the exact screenshots, document pages or approved app surface.
  Confirm the agent has the required input and tools before assigning work.
- Specify the desired state, the visible evidence for success and which
  actions are permitted. A read-only file sandbox does not define what an
  external UI tool may do. Leave submissions and side effects out of a review.
- Ask the reviewer to distinguish visible facts from interpretation and to
  flag illegible or missing details. For ambiguous behavior, give Sol or
  Astra the relevant code and the visual observations for deeper analysis.

## Example

```
Compare the two supplied settings screenshots. Check focus indicators,
clipped labels and whether the selected account is visible at both widths.
Return the screenshot name, location, observed issue and expected behavior.
Flag any area you cannot read. Do not operate the live app.
```

Source: [Codex models](https://learn.chatgpt.com/docs/models).
