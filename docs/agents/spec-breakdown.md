# Break down a GitHub specification into tickets

Keep GitHub read-only until the maintainer explicitly approves the current breakdown.
Use the [issue tracker guide](issue-tracker.md) for GitHub operations.

## Check existing work

Start with the original GitHub issue, even if you have a previous proposal.

1. Read the full specification, its discussion, and the linked decisions.
   Check the repository guidance.
   Follow the [domain documentation guide](domain.md) to check the glossary and applicable architecture decisions.
2. Inspect all open and closed sub-issues and their blocking relationships.
   Search for issues that reference the specification but lack the parent link.
   Match outcomes by the work each ticket covers, even if titles differ.
3. Show the maintainer which issues cover which outcomes.
   Distinguish missing links from missing tickets.
4. If sources conflict or tickets overlap, flag any choices that affect the split.
   Explain the effect on the tickets or their blockers.
   Recommend a resolution for the maintainer to confirm.
5. If the tickets and links cover the full specification, end with a coverage report.
   If an earlier publication left gaps, follow the [recovery steps](#resume-an-interrupted-publication).

## Agree on the breakdown

Propose new tickets only for missing outcomes.

1. Keep each ticket small enough for one fresh implementation session.
   Choose an end-to-end result that a worker can verify once its blockers are complete.
2. Present a numbered list. Give each ticket a title, an observable outcome, and its blockers.
   Include only prerequisites that prevent implementation from starting.
   Refer to existing tickets by issue number.
3. Ask whether to resize, merge, or split tickets or change their blockers.
   After feedback, show the revised proposal with the maintainer's decisions.
4. Wait for explicit approval of the latest proposal.
   Approval authorizes creation of the proposed tickets with their specified links.

## Publish the tickets

Preserve the parent's title, body, labels, and open or closed state.
Leave existing tickets intact.

1. Draft each new ticket with the [ticket template](ticket-readiness.md).
   Record the parent, intended outcome, relevant sources, and observable acceptance criteria.
   Include decisions from the discussion so another agent can resume without the chat.
2. Create one sub-issue per approved new ticket, blockers first.
   Set `needs-refinement` as the only [workflow state](triage-labels.md) at creation.
   Use `--parent` and, where needed, `--blocked-by` with GitHub issue numbers.
3. Read back each new ticket. Compare the title and body with the draft.
   Confirm that `needs-refinement` is its only workflow state.
   Check the parent and exact blocker list against the approved breakdown.
   If any check fails, follow the [recovery steps](#resume-an-interrupted-publication).
4. Return links to the verified tickets. Offer to refine them now or later.
   Stop before refinement, independent review, ticket approval, or dispatch.

## Resume an interrupted publication

If a write fails or the result is uncertain, pause publication.

1. Check what GitHub saved, including issues that lack a parent link.
   Report the saved issues, missing tickets or links, and the next action.
2. Before retrying, compare the issues and links with the approved breakdown.
   If the match or approval is unclear, ask the maintainer before writing.
3. Reuse existing issue numbers. Retry only the missing parts of the approved publication.
   If a new ticket lacks an approved link, add only that link.
   Report unrelated discrepancies without changing existing tickets.
4. Verify the full breakdown before you return the links and offer refinement.
