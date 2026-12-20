# WO-NNN — Audit: area and standard

**Status:** Draft | Ready | In Progress | Review | Complete
**Priority:** P0 | P1 | P2 | P3
**Effort:** S | M
**Owner:** human or team
**Services / Areas:** the single findings file this WO writes (new), this WO, and the read-only paths it reviews

An audit or review WO produces findings, not code. Size it so one run can finish
it (see [run contract](../docs/run-contract.md#sizing)); split large audits by
area, one findings file per WO. A planner consolidates the findings files.

## Problem

Why this area is reviewed now, and against which standard (for example a named
checklist and version). Name the area precisely: paths, services or routes.

## Decision Context

- Scope and the explicit list of items to review (routes, files, services).
- Findings already filed; do not repeat them.
- Where results go: only the findings file named above.
- Open decisions:

## What To Build / Fix

1. Enumerate every item in scope and reconcile the count by a second method.
2. For each item record what was checked and the result.
3. Write findings with ids, in the findings file.
4. Mark every item and area **covered** or **not covered**, with evidence.

Each finding states: severity, standard reference, evidence with file and line,
preconditions, and a recommended fix. Critical exploit detail goes to the owner
by handoff only, never into the findings file or a pull request.

No claim of safety for anything not read. An item that was not reviewed stays
marked "not reviewed".

## Expected Change Surface

- **File ownership:** exactly the paths in Services / Areas.
- **Docs impact:** the findings file only.

## Out Of Scope

Live testing against a running system; fixing findings; other areas of the
split; the consolidated report (the planner writes it).

## Do NOT Change

Source, workflow, configuration or settings. No secrets, tokens or live
hostnames in the file.

## Acceptance Criteria

1. Every item is marked covered or not covered, with evidence.
2. Each finding has severity, standard reference, evidence, preconditions and a fix.
3. No claim of safety for an item marked not covered.
4. Validation passes.

## Validation Plan

The planner spot-checks at least two findings and two "covered" claims against
the code.

## Execution

- **Branch:**
- **Risk tier:** documentation only
- **Depends on:**
- **Human verification required:** Yes (owner reads the findings)
- **Reviewer / approver:**

## Closeout

- Verification evidence:
- Coverage summary (covered / not covered):
- Follow-ons filed (including WOs for uncovered items):
- Residual risks:
- Docs impact:
- Status surfaces reconciled:
