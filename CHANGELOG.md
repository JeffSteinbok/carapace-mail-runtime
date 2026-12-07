# Changelog

## Unreleased

- Added negated rule conditions and a log of why each rule matched.
- Improved email-to-agent handoffs with a unique email delimiter, improved HTML body handling, and optional reply channel and recipient settings.
- Added configurable decision gates for rule actions and restricted new gate log files to the owner.
- Isolated action errors so one failed action does not stop subsequent actions.

## 1.0.6

- Added the `session` option to the `prompt_email` handoff payload.
