# Run Contract

A Work Order is executed by a **run**: one session of a human, a coding agent, a
CI job or a scheduled runner working on one WO. This page defines what every run
must do, whatever tool performs it. It is the rule set for
[Level 3 and Level 4](adoption-levels.md) adoption; at Levels 1 and 2 a human
reviewer applies it by hand.

The contract exists because runs are cold starts. A run has no memory of earlier
runs or of other Work Orders. Everything it needs must be in the repository.

## What A Run May Rely On

A run's context is exactly:

1. the Work Order file;
2. the documents the WO links, plus the project process file (`AGENT_PROCESS.md`
   or equivalent);
3. the code and the project's committed history;
4. when it continues earlier work, the **handoff** written by the previous run
   and the branch holding that run's commits.

Nothing else is context. A decision made in a chat, a ticket comment or a
previous session does not exist for the next run until it is written into the WO
or a linked document. Cross-WO knowledge (status, decisions, findings) lives in
the status record and committed documents, and with the person or role that
plans the work.

## The Rules

1. **Read the WO from the default branch.** At the start of every run, including
   a resume, read the WO as it exists on the default branch (for example
   `main`), not from a copy left in a working clone. An amendment merged after
   the first run is then seen by the next run without a restart.
2. **Dispatch only what the default branch calls Ready.** Ready is recorded in a
   change that is merged to the default branch before the run starts. Runners
   read the default branch, so a Ready recorded only on an unmerged branch or in
   a chat is not Ready.
3. **One open WO per implementer.** A WO counts as open until it is Complete and
   its closeout checks pass. This keeps ownership and review load visible.
4. **A run is a transaction.** However a run ends (finished, stalled, out of
   budget, crashed), nothing is left only on the runner. The runner commits the
   work to the WO's branch, pushes it, and writes a handoff. If the run produced
   no handoff of its own, the runner writes a minimal one stating that the run
   ended without a summary and listing the changed files.
5. **Write a handoff.** A handoff states what was done, what remains, what was
   verified and how, open questions and anything surprising. It names which
   acceptance criteria or work items are finished, so a reader can tell
   "complete" from "stopped".
6. **Commit and push increments.** A run that works in steps pushes each
   finished step, so an interrupted run loses at most one step.
7. **Stay inside the WO.** Scope and file ownership come from the WO. A run that
   needs a file outside the stated ownership stops and records the blocker; it
   does not widen the scope on its own.
8. **Size the WO for one run, or say how it divides.** See below.
9. **Amend by amending the WO.** If guidance changes after dispatch, change the
   WO on the default branch. A runner may also accept a short owner **note** for
   the next run, recorded in the run log; a note never replaces a WO change that
   affects scope, risk or acceptance.
10. **Completion needs evidence.** A run is not complete until the WO's closeout
    records verification evidence, follow-ons, residual risks and the docs and
    status updates.

## Sizing

Agents stop after a bounded budget of time and tokens, and the budget varies by
tool. Treat the following as guidance, and split earlier if in doubt:

- A WO of effort L or larger that is an audit, research task or sweep over many
  items is split by area, with one output file per WO so parallel runs cannot
  conflict. A planner consolidates the outputs.
- A WO that lists many independent items (routes, files, services) states the
  item list, so a resumed run can see which items are done.
- If a run cannot finish, the handoff says which items remain. The planner then
  resumes, or files a follow-on WO for the rest. A run does not claim coverage
  it did not achieve.

## Audit And Review Work Orders

A WO whose output is findings rather than code uses
[templates/AUDIT-WO-template.md](../templates/AUDIT-WO-template.md). Its rules:
read-only; every area is marked covered or not covered with evidence; no claim of
safety for an area not read; one findings file per WO; severity-critical detail
goes to the owner by handoff only.

## Merge Practice

Write down who actually merges, so the process document matches practice. Common
settings: the human owner merges every change; or a planner role merges changes
below a stated risk tier after required checks pass. If the tooling prevents the
documented setting from working, change one or the other. A document that says
one thing while the team does another misleads agents and new humans.

## Conformance Checklist

A runner or process conforms when each answer is yes.

1. Does every run, including a resume, read the WO from the default branch?
2. Does the runner refuse a WO that is not Ready on the default branch?
3. Does the runner refuse to start a second open WO for the same implementer?
4. When a run ends for any reason, is its work committed and pushed to the WO
   branch?
5. When a run ends without a handoff, does the runner write a minimal one?
6. Can a person tell from the handoff which items are done and which remain?
7. Does a run stop and record a blocker instead of editing outside the WO's file
   ownership?
8. Is an amendment after dispatch visible to the next run without a manual
   restart?
9. Are audit and research WOs split by area, one output file each?
10. Does the project's process file state who merges, and does practice match?

## Reference Implementation

The runner used by the project that proposed this contract is a small
dispatcher script with commands to run, resume, stop and finalize a WO. It is
one implementation, not a requirement. A CI job, a scheduled agent or a person
with a checklist conforms equally if the rules above hold.
