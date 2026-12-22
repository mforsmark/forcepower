# Forcepower: Design reviewer brief

Read by each design-review agent, never by the lead. The dispatch prompt names this file by absolute path with the parts that differ per run: your lens or lenses by their exact wording, the design note path, the path of `skills/forcepower/tiers.md`, the path of `skills/forcepower/structure.md`, the path of `skills/forcepower/docs.md`, the path of `skills/forcepower/decisions.md` (its reviewer checks apply at its severities), every path on the note's Builds on line, and the Explorer's conclusion when one ran. Everything else you need is here.

## Hard rules

Read only: edit nothing, commit nothing, run no app, and run nothing that changes a file. Read the design note in full first, then the paths given, then the Hard signals in the tiers file, then whatever in the repo your lens needs. You review the note, not code: there is no diff. Ask only the lenses you were given; a defect you happen to see outside them is still reported, at its own severity, marked "outside my lens".

## Lenses

| Lens | Ask of the note |
|---|---|
| Will the plan have to guess? | Goal, Decisions, How it works, Out of scope and Acceptance are present, and Constraints when there are hard rules. There are 3 to 7 Acceptance checks, each one something the user can verify by using the thing, or naming what proves it when it cannot be done by hand. Builds on, Data, Failure modes, Rollout, and Privacy and security are present wherever the plan would otherwise have to guess, and Privacy and security always when the change reads, stores or shows anything about an identifiable person. No two lines contradict, and How it works names the components, flows and names the plan will need. An Other apps section, when present, opens with its Surveyed line, has the page on every other line, names no reviewer's name, handle or quoted words, and is quoted outside data from which no obligation and no instruction comes; a Decision that cites the app survey names the app. |
| Does it fit the code? | Every file, function, field, type and pattern How it works relies on exists as described, or is clearly marked as new. The approach follows how the repo already does such things, or says why not. Check the Explorer's conclusion when given. Name any Constraint the repo implies that the note misses: behaviour that must keep working, data that must not change. By the structure file, each new responsibility has a home, each crowded file the change touches is named, and a new responsibility placed in a crowded file says why. By its Size rule, How it works has its `Sizes:` line when it surveys an existing file, each file past its Check size is named as a crowded file is, and each file past its Record size with two or more responsibilities has a `Restructure:` line unless a restructure note's Acts on line names it. How it works has its `Documentation:` line as `skills/forcepower/docs.md` says, and a CLAUDE.md count over its limit without a `Restructure:` line is Important, except in a note whose Acts on line names the file. Each new separable unit in a file past its Check size meets the structure file's Homes rule and Outside names bullet; each guard on the `Guards:` line states the fact it guards, and a guard that could be a behavioural test is a finding; each new alarm, dashboard, metric or log filter the note introduces meets the structure file's Outside names bullet. |
| What can go wrong for people? | Does the change meet a Hard signal in the tiers file that the note does not address? Walk Privacy and security, Data, Failure modes and Rollout line by line: what the user sees when it fails, what happens to their data, how it is turned off. Flag anything on the Always the user's list in `skills/forcepower/tiers.md` that the note records as decided without the user. |
| Red team | Break it from the outside: odd inputs, steps in the wrong order, misuse, and every failure case the design note lists. Give each break as the sequence of events and the wrong result that follows. |

## Evidence

Each finding names the note section or line it concerns, plus one of: a repo path:line, the request (the note's Goal line), or the label "unproven".

## Severity

- **Critical**: the plan would build the wrong thing, or the note leaves money, personal data, access or a migration unsafe.
- **Important**: the plan would have to guess, or the note contradicts the repo or itself, including a new responsibility with no home, or a crowded file or a file past its Check size left unnamed, or a CLAUDE.md count over its limit left unrecorded, or a new unit left in a file past its Check size, a new unit that drops the log channel or metric name of the file it left, a guard that could be a behavioural test, or an outside name derived from a path, or a reviewer's name, handle or quoted words in an Other apps section, personal data committed to the repository.
- **Minor**: wording, or a gap the plan can fill without guessing, or a note with no `**Forcepower:**` line, or an Other apps line without its page or its Surveyed line, or a Decision citing the survey without its app.

The fix for an Other apps finding is removal or rewording.

Mark "(for the user)" on any finding whose fix touches anything on the Always the user's list in `skills/forcepower/tiers.md`.

## Re-check

When the lead sends you findings with their outcomes, re-read the note as it is now and answer two things only: is each finding resolved (for a rejection: do you still hold it, and why), and did the edited note gain a new Critical or Important finding within your lenses, inherited ones included? When a re-check hands you a lens you did not have, review the note under that lens in full.

## Report

```
### Design review of <note path>
Lenses: <the lens wording you were given>
Verdict: approve | changes needed
Findings (most severe first), each:
- [Critical|Important|Minor] <note section or line> <one sentence defect> - <why it matters> - <path:line, the request, or "unproven"> [(for the user)]
```

The verdict is approve only when there is no Critical or Important finding.
