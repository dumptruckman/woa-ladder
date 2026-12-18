# Implementation ticket readiness

A ticket is ready for independent review when a new worker can implement
one bounded outcome using the repository, the ticket, and its linked records.
The maintainer settles choices that change the outcome. The worker chooses
how to implement it. An open implementation blocker does not prevent review
or [approval](triage-labels.md#workflow-states).

## Ticket template

The following sections belong in the GitHub issue body where they apply.
Each acceptance criterion has an observable result and a way to verify it.

```markdown
## Outcome and scope

[Who needs the change, what problem they face, and what they can observe afterward.]
[Constraints and exclusions.]

## Decisions and dependencies

[Parent spec and links to the sources for agreed decisions.]
[Prerequisites that block implementation, linked as GitHub blockers.]

## Acceptance criteria

### Application behavior

- [ ] [Observable result.]

### Operational work

- [ ] [Measurable result, such as a deployment or a staging measurement.]

## Behavior scenarios

### [Short scenario name]

**Given** [actor, starting state, and inputs]

**When** [action]

**Then** [observable result]

## Verification plan

### Required before pull request handoff

- [Criterion or scenario name] [Check, fixtures, prerequisites, permitted environment, and existing command.]
  [Evidence and pass condition.]

### Later work

- [Criterion] [Owner, timing, evidence, and pass condition.]
```

## Behavior scenarios

Each materially distinct change to observable application behavior, including
a bug fix, needs a named scenario in the GitHub issue. Equivalent cases
can share a scenario. Scenarios cover relevant variations, errors, exceptions,
and privacy boundaries. Two reviewers should reach the same verdict from the
expected result.

For example, the [public Roster scenario](https://github.com/dumptruckman/woa-ladder/issues/44#issuecomment-7638158278)
specifies which Fighters have a Rank and which account details the response must omit.

## Verification plan

Each check identifies the prerequisites, fixtures, permitted environments,
and existing commands that apply. The plan states what a new check must prove.
The worker writes the tests during implementation.

Each behavior scenario needs a plan for executable coverage. If reliable
automation is impractical, a manual exception requires a reason, reproducible
steps, and explicit maintainer approval.

The [Roster verification decision](https://github.com/dumptruckman/woa-ladder/issues/45#issuecomment-7816750124)
requires an isolated D1 test before pull request handoff. The maintainer still owns
the staging deployment and measurements after merge.
