# Claude Haiku 5.5

For searches, extraction, classification and small bounded edits.

- **Effort:** default `medium`. Try `low` for repeated simple tasks and `high`
  for longer ones.
- Write a short brief: one objective, an explicit search scope and a result
  format.
- For extraction, have it distinguish absent data from unreadable data. For
  structured output, validate the schema and check for an empty answer.
- At lower effort, ask for the evidence explicitly. A coding brief names one
  meaningful check it may run and requires a report if the check could not run.
- Have it send unclear cross-file decisions back to the parent.
