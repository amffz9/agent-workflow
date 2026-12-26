# Claude Fable 5.2

For difficult investigations, architecture decisions and long tasks where
Opus 5.6 at higher effort still falls short. It costs twice as much as Opus.

- **Effort:** Claude Code defaults to `medium`. Try `high` on hard work. At
  lower levels, ask for completion through the final check.
- Leave room to test competing explanations.
- Say which local actions are approved and which need confirmation. Ask for a
  specific blocker if work stops; a progress update should name what is still
  open while it carries on with permitted steps.
- Say where a subagent may help and who integrates the result. For an
  independent review, ask for direct analysis and no further delegation.
