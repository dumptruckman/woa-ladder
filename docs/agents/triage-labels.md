# Triage labels

## Workflow states

Each implementation ticket has one workflow state. A state change replaces
the old state label and preserves unrelated labels.

| Role | GitHub label | Meaning |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | A maintainer needs to evaluate the issue. |
| `needs-info` | `needs-info` | The reporter needs to provide more information. |
| `needs-refinement` | `needs-refinement` | A captured idea or implementation ticket still needs work, decisions, or independent review. |
| `needs-approval` | `needs-approval` | The current ticket passed independent review and awaits maintainer approval. |
| `ready-for-agent` | `ready-for-agent` | The maintainer explicitly approved the published implementation ticket. It may still have blockers. |
| `ready-for-human` | `ready-for-human` | A human needs to implement the issue. |
| `wontfix` | `wontfix` | No further work is planned. |

Approval of a breakdown authorizes ticket creation only. Each new ticket stays
in `needs-refinement` until a fresh reviewer confirms that the current draft
meets the [readiness standard](ticket-readiness.md). Only then can the
preparing agent move the ticket to `needs-approval`. Dispatch requires a
separate maintainer request.

## Issue types

The `spec` label identifies a specification for breakdown, even before it has
children. A specification or an issue with children is ineligible for dispatch.
Wayfinder labels describe the [map or task](issue-tracker.md#wayfinding)
independently of the workflow state.
