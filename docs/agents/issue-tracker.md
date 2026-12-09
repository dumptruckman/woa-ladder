# Issue tracker

Use GitHub Issues in `dumptruckman/woa-ladder` for tickets and specs. Pass
`--repo dumptruckman/woa-ladder` to `gh issue` and `gh label` commands.

- **Create** with `gh issue create --title "..." --body-file <file>`.
- **Read** with `gh issue view <number> --json number,title,body,labels,comments`.
- **List** with `gh issue list`, using `--state` and `--label` as needed.
- **Comment** with `gh issue comment <number> --body-file <file>`.
- **Label** with `gh issue edit <number> --add-label <label>` or
  `--remove-label <label>`.
- **Close** after posting the reason with `gh issue comment`, then run
  `gh issue close <number>`.
- **Link a sub-issue** with `gh issue create --parent <parent>` or
  `gh issue edit <parent> --add-sub-issue <child>`.
- **Link a blocker** with `gh issue create --blocked-by <blocker>` or
  `gh issue edit <child> --add-blocked-by <blocker>`. A ticket is unblocked
  when every blocker is closed.

## Pull requests

**PRs as a request surface: no.**

## Wayfinding

Use one issue labeled `wayfinder:map` for the map. Create tickets as
sub-issues and label them `wayfinder:research`, `wayfinder:prototype`,
`wayfinder:grilling`, or `wayfinder:task`.

List sub-issues in map order with
`gh api --paginate repos/dumptruckman/woa-ladder/issues/<map>/sub_issues`.
Look for open, unassigned tickets with no open blockers. Check open blockers with
`gh api repos/dumptruckman/woa-ladder/issues/<number> --jq .issue_dependencies_summary.blocked_by`.

Claim a ticket with `gh issue edit <number> --add-assignee @me`. To resolve
it, comment with the outcome and close the issue. In the map's Decisions
so far section, record the decision and link to the ticket.
