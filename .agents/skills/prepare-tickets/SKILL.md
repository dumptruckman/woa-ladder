---
name: prepare-tickets
description: Save a WOA Ladder idea for later in GitHub, find captured ideas, or start refinement when a maintainer asks to create a ticket.
---

# Prepare tickets

Use the [issue tracker guide](../../../docs/agents/issue-tracker.md) for GitHub operations.
Choose the task from the maintainer's request, even when they invoke `/prepare-tickets` by name.
None of these requests authorizes implementation.

## Save an idea for later

Capture the idea without an interview. An incomplete idea is enough.

1. Choose a title that describes the idea.
2. Start the body with the heading `## Captured idea`. Include the idea, available context, supplied sources, and open questions under that heading. Leave unresolved choices open.
3. Create one open issue with `needs-refinement` as its only workflow state.
4. Return the issue link and stop.

## Find captured ideas

Keep lookup read-only. Do not start refinement.

1. List all open issues with `needs-refinement` across all pages. Exclude pull requests.
2. Keep only issues whose body contains the `## Captured idea` section. An ordinary ticket can have the same label.
3. Return each issue link with the idea, context, sources, and open questions.
   If the lookup succeeds but finds no matches, report that there are no open captured ideas.

## Start a ticket

Treat "create a ticket" as a request to refine by default.
Compare the request with the [readiness standard and ticket template](../../../docs/agents/ticket-readiness.md).
Identify what the repository and linked decisions already settle before you ask about gaps.
Do not publish a capture or mark the ticket ready.

When you save a refinement draft for a captured idea, replace the `## Captured idea`
section in the same issue. Preserve its context, sources, and unresolved questions.
Keep the ticket in [refinement](../../../docs/agents/triage-labels.md#workflow-states).
