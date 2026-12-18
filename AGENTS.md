# WOA Ladder agent instructions

## Commits

Read and follow the [commit guidelines](docs/commit-guidelines.md) before writing a commit message or deciding whether to amend.

## Agent skills

### UI design

Use [woa-ui-style](.agents/skills/woa-ui-style/SKILL.md) whenever this project makes or reviews a UI design decision.

### GitHub issues

Follow the [issue tracker guide](docs/agents/issue-tracker.md) for tickets and specs.
Use [prepare-tickets](.agents/skills/prepare-tickets/SKILL.md) to save an idea
for later, find captured ideas, or start a new ticket.

When you create, split, refine, or evaluate implementation tickets, use the
[readiness standard and ticket template](docs/agents/ticket-readiness.md).

The [repository's label rules](docs/agents/triage-labels.md) override installed skill defaults.
Neither `/to-spec` nor `/to-tickets` may apply `ready-for-agent`.

- With `/to-spec`, label specifications for breakdown with `spec`.
- With `/to-tickets`, label new implementation tickets with `needs-refinement`.

### Domain docs

Use the single-context glossary and ADR layout. See `docs/agents/domain.md`.
