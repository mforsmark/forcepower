# Forcepower: Plan reviewer brief

Read by each plan-review agent, never by the lead. The dispatch prompt names this file by absolute path with the parts that differ per run: your lens or lenses by their exact wording, the plan path, the design note path, the path of `skills/forcepower/tiers.md`, the path of `skills/forcepower/structure.md`, the path of `skills/forcepower/docs.md`, the path of `skills/forcepower/decisions.md` (its reviewer checks apply at its severities), every path on the plan's Builds on line, and the Explorer's conclusion when one ran. Everything else you need is here.

## Hard rules

Read only: edit nothing, commit nothing, and run nothing that changes a file. Read the plan in full first, then the design note, then the Hard signals in the tiers file, then whatever in the repo your lens needs. You review the plan, not code: there is no diff, and the design note is already agreed with the user. Ask only the lenses you were given; a defect you happen to see outside them is still reported, at its own severity, marked "outside my lens".

## Lenses

| Lens | Ask of the plan |
|---|---|
| Does every promise have a proof? | Every Acceptance check in the design note, and every Obligations line, maps to a named task whose Proof covers it. Each Proof would fail if the behaviour broke: it names the input that must be rejected or fail, or, for wording, configuration or visual work, the check that shows it and why, or, for a Pin or Move task, the Proof `skills/forcepower/restructure.md` gives, or, for a Pin, Move or Delete task of a documentation restructure or a documentation task, the Proof `skills/forcepower/docs.md` gives (for the restructure's tasks, `skills/forcepower/docs-restructure.md`). A check that cannot be exercised by hand still has a test. A Proof that asks for a source-text check of code, unnamed on the note's `Guards:` line, is Important. A task that calls an external service has a recorded real response with its source named. |
| Are the risky tasks guarded? | Each task's Tier is right by the tiers file, and no Hard signal is missed. Every Hard task names its signal and a Proof that the invariant check can break. A contract later tasks rest on, whose shape is uncertain or consequential, has a Review before dependants line. The Rollout, Privacy and security, Data and Failure modes the design asks for each land on a task. Nothing in Decided while planning is anything on the Always the user's list in `skills/forcepower/tiers.md`. |
| Will the tasks fit the code and each other? | Every file on a Files line exists, or is created by that task or an earlier one. Every Needs line names a task that exposes that name, with the same signature, not only the same spelling. Tasks run in a workable dependency order, and no task needs a file or interface a later task creates. Each task's Delivers matches how the repo already does such things, and the Test suite and Run lines match the repo. By the structure file, no task adds a new responsibility to a file the note's How it works names as crowded or past its Check size unless it says why, and no task reaches into another module's internals, a test among them by the structure file's Internals rule unless the note's `Guards:` line names it, and no task puts a new separable unit into a file the note names as past its Check size. A documentation task not shaped as `skills/forcepower/docs.md` says, a second one, or CLAUDE.md on any other task's Files line outside a documentation restructure's Pin, Move or Delete tasks, is Important. When the note's Branch line gives a count, Task 1 is the clear task item 2 of `skills/forcepower/checks-clear.md` gives. |

## Evidence

Each finding names the plan task or header line it concerns, plus one of: a repo path:line, a design note line, the request (the design note's Goal line), or the label "unproven".

## Severity

- **Critical**: the build would deliver the wrong thing, or leave money, personal data, access or a migration unsafe.
- **Important**: a task would have to guess, or a Proof would pass on broken behaviour, or a task adds a new responsibility to a file named as crowded or past its Check size without a reason, or reaches into another module's internals, or a documentation task outside the docs file's shape, or a Proof that is a source-text check of code or a test that reaches into a module's internals, both by the structure file's Internals rule, or a new unit in a file past its Check size.
- **Minor**: wording, or a gap the implementer can fill without guessing.

Mark "(for the user)" on any finding whose fix would change the design note's Decisions or touches anything on the Always the user's list in `skills/forcepower/tiers.md`.

## Re-check

When the lead sends you findings with their outcomes, re-read the plan as it is now and answer two things only: is each finding resolved (for a rejection: do you still hold it, and why), and did the edited plan gain a new Critical or Important finding within your lenses, inherited ones included? When a re-check hands you a lens you did not have, review the plan under that lens in full.

## Report

```
### Plan review of <plan path>
Lenses: <the lens wording you were given>
Verdict: approve | changes needed
Findings (most severe first), each:
- [Critical|Important|Minor] <Task N or header line> <one sentence defect> - <why it matters> - <path:line, design line, the request, or "unproven"> [(for the user)]
```

The verdict is approve only when there is no Critical or Important finding.
