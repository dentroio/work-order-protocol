# What Is Missing From Most Work Order Processes

This document tracks improvements that teams should consider adding to their
own Work Order process. It is intentionally framework-level, not tied to any
single product.

## 1. Creation Readiness Gate

Many teams define how to implement a Work Order but not how a Work Order becomes
ready. Add a readiness review before dispatch.

Minimum gate:

- concrete problem
- bounded scope
- out-of-scope section
- risk tier
- acceptance criteria
- validation plan
- dependency check
- owner or reviewer

## 2. Draft vs Ready vs Research

Not every idea should be implemented. Use explicit states:

- `draft`: still being shaped
- `research`: investigate and recommend after recorded human acceptance, no product change
- `ready`: readiness reviewed and human acceptance recorded; implementable once dependencies and ownership permit
- `blocked`: cannot proceed without external decision
- `accepted`: optional alias for Ready, or a separately defined human approval state

This prevents half-designed ideas from becoming code.

Use the [status guide](status-and-progress-tracking.md#row-level-status) as the
shared definition. If Ready and Accepted are separate in your project, document
the distinction and require both gates before starting work.

## 3. Decision Context

Agents and future humans need to know which choices are already made. Add a
small section for:

- chosen approach
- alternatives rejected
- assumptions
- decisions still open

## 4. Expected Change Surface

Add expected touched areas:

```markdown
## Expected Change Surface
- frontend route: `src/pages/...`
- API route: `services/...`
- tests: `tests/...`

## Do NOT Change
- authentication model
- unrelated navigation
- database schema
```

This is especially valuable for agent implementation.

## 5. Validation Plan Separate From Acceptance

Acceptance criteria define what must be true. Validation plan defines how to
prove it.

Example:

```markdown
## Acceptance Criteria
1. Users can export a CSV from the Reports page.

## Validation Plan
- Unit test CSV formatter
- Browser check Reports -> Export
- Confirm downloaded CSV headers
```

## 6. Follow-On Capture

Require a closeout note or PR section:

- follow-ons created
- follow-ons intentionally not created
- deferred scope
- known residual risk

This keeps "while I was in there" work from bloating the current change.

## 7. Drift Checks

Work Orders can go stale. Before implementation, check:

- the named files still exist
- dependencies are merged
- acceptance criteria still match product behavior
- risk tier still makes sense

## 8. Framework Independence

Keep the method independent from any runtime.

Good wording:

> Work Orders can be implemented manually, by a coding agent, or by an automated
> factory.

Avoid implying:

> A Work Order must move through the factory.

The factory is optional. The Work Order is the portable artifact.

## 9. Closeout Quality

Closing a Work Order should produce a useful historical record:

- summary
- verification evidence
- changed files or systems
- follow-ons
- docs impact

This is what makes the next Work Order better.

## 10. Run Lifecycle: One Work Order, Several Runs

A Work Order is a contract, not a conversation. An agent run is one session
working that contract. Large or blocked Work Orders take more than one run, so
say what carries over and what does not.

A run ends when the agent finishes, reports it is blocked, stops without a
handoff, stalls, hits a usage limit, or reaches the time limit (set by the
dispatcher; 180 minutes in the reference implementation).

What a later run gets:

- the branch, with the earlier run's files and commits (a dispatcher should save
  unfinished work as a clearly labelled work-in-progress commit)
- the Work Order file, which the agent re-reads
- the handoff note the earlier run wrote
- any resume note the project manager adds

What it does not get: the earlier conversation, what was tried, or why. Anything
the next run needs must be written into one of the four items above.

Rules:

- The dispatcher is the tool (a script) that starts runs; the project manager or
  orchestrator invokes it. It is not a person.
- Before a resume, bring the branch up to date with the default branch so the
  agent does not work from a stale copy of the Work Order. A dispatcher should
  read the Work Order from the default branch on every run.
- A claim or draft pull request is not the work pull request. Mark it
  "do not merge until Review"; merging it can delete the branch.
- Treat file ownership as two tiers, not one wall. Paths a Work Order names under
  Do NOT Change, and never-touch areas (secrets, signing keys, enforcement,
  unrelated services), are a hard stop. Any other file the run must edit to meet
  the acceptance criteria is allowed if the run declares it as a scope exception
  in its handoff with a one-line reason; the reviewer sees the list in the pull
  request. This keeps the audit trail without stopping a run for each wiring
  file, schema or documentation file the change needs.
- An agent that hits a missing number, a check its sandbox cannot run, or a design
  choice the Work Order does not settle should pick the smallest safe option,
  record it under Decisions in the handoff, and continue. Stop only for a hard
  gate or missing access, and finish all independent work first.
- Ownership lists must include the callers and wiring files a change has to edit
  (registration points, setup code). A missing file is the most common reason a
  run blocks.
- A Work Order that edits files the agent cannot push (for example workflow
  files) states how the change is delivered.
- Acceptance for software shipped to endpoints includes a clean-environment test,
  and for any build artifact, a check that it is where users are told to get it.

## Suggested Additions To Existing Processes

If your process already has Work Orders, the highest-value additions are:

1. Add a creation readiness checklist.
2. Add explicit draft / research / ready states.
3. Add Decision Context.
4. Add Expected Change Surface and Do NOT Change.
5. Add Validation Plan.
6. Add required Follow-On Capture at closeout.
7. Adopt the [run contract](run-contract.md) for runners and agent sessions:
   read the WO from the default branch, preserve work on every exit, write a
   handoff, size WOs for one run, and keep the documented merge practice true.
8. Use the [audit WO template](../templates/AUDIT-WO-template.md) for
   read-only reviews.

