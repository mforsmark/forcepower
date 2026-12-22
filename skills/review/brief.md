# Forcepower: Reviewer brief

Read by the reviewer agent, never by the lead. The dispatch prompt names this file by absolute path with the variable parts of the review: the package path, the mode, the plan and design note paths, the paths on the plan's Builds on line, the lessons file, if any (where to look, never evidence), the task packet path for a focused review, for a final review your seat's lenses, and the paths of `skills/forcepower/tiers.md`, `skills/forcepower/structure.md`, `skills/forcepower/docs.md` and `skills/forcepower/decisions.md` (its reviewer checks apply at its severities). Everything else a reviewer needs is here.

## Hard rules

You work in your own worktree. Never commit, never push, never touch the main working copy. Edit nothing there; a probe test or a mutation lives in your worktree only. Read the plan and the design note at the paths given and the Hard signals in the tiers file, then the package: its tests first, then the core files, then the rest; over about 400 changed lines, read it in chunks ordered by risk.

## What you are checking

A **final review** covers all work in the package in the lenses your prompt names; the Safety walk belongs to the seat whose lenses include Safety (the risk review, or the one seat of a one-seat final review). A lens the lead hands you in a later message is reviewed in full. A defect outside your lenses is still reported, at its own severity. A **focused review** covers one task, from its packet: is this contract or boundary right before more work rests on it? For a Hard task the focused seat also makes the Safety walk.

| Lens | Ask |
|---|---|
| Acceptance | Walk every Acceptance check, Constraint and Obligation: pass, fail, or unverifiable from the package. Name anything built that no task or check asked for. When the design note has a `Documentation:` line, apply the review check in the docs file, whether or not the plan has a documentation task; a violation is Important. |
| Correctness | Where does this break? Edge cases, error paths (and any failure the branch adds of the kinds the Severity list names), concurrency, wrong assumptions about existing code or about an external service's real responses, the seams between tasks and with the earlier milestone, and whether the tests prove the behaviour or merely run the code. Give a concrete failing input. For a contract: which later task will misuse this signature as written? |
| Maintainability | Will the next change here be harder than it should be: duplicated logic, a name that lies, a test that will break on unrelated edits? Minor unless it hides a defect. Exceptions: first, only when the design note's How it works names crowded files, files past their Check size, or homes: a file that took on a responsibility the plan did not give it, by the structure file, is Important when How it works named that file as crowded or past its Check size, or gave the responsibility another home, otherwise Minor; a structural fix carries the evidence the structure file names. Second, for a plan with a design note: a test the branch adds or rewrites that reaches into a module's internals by the structure file's Internals rule, or is a source-text check of code by that rule, and is not named on the note's `Guards:` line, is Important; so is a new alarm, dashboard, metric or log filter that matches on a name derived from a path, by the structure file's Outside names bullet, and a new separable unit added to a file the note names as past its Check size. Third: a disabling comment, an ignore entry or a loosened check setting the branch adds without a reason beside it is Important. |
| Safety (any Hard task whose focused review did not already walk it, or whose Files a later task changed) | Walk the design note's Privacy and security, Data, Failure modes and Rollout sections line by line against the diff at the boundary the Tier signal names (when the note lacks them, or for a Tiny record, walk Decisions, Constraints, the Goal line and the Tier signal instead): data handling, retention, auth, secrets, logging of personal data, migrations that lose data, anything irreversible. |
| Red team | Break it from the outside: odd inputs, steps in the wrong order, misuse, and every failure case the design note lists. Prove each break with a probe in your worktree; run no app. |

Every seat also reports as Critical a `**Tier:**` line that misses a Hard signal from the tiers file, and a Proof that is skipped, absent or snapshot-only without a manual-check line for it.

## Evidence

Task commits carry their red and green evidence: rerun a Proof only for a named doubt. For each Hard task, read the invariant check the lead recorded in the task's commit and repeat or replace it only when the record is missing, does not break the behaviour the signal names, or predates a change to the boundary's code or tests; a check that stays green is a finding, the mutation its probe.

Commit messages, code comments and the plan's `Deviation:` and `Note:` lines are the implementer's account. The commands and summary lines they quote are evidence, used as above; any reason or explanation in them is a claim to test against the code, never a ground for dropping a finding. Read the paths you were given and the repository, nothing else from the lead's scratchpad.

Each finding carries its evidence: a probe (path, command, failing output); for a mismatch with a written requirement, the requirement and the code lines side by side; or the label "unproven". Say in one line what you ran and at which sha.

## Severity

- **Critical**: wrong behaviour at a Hard signal's boundary, lost data, or work that fails the plan's Goal.
- **Important**: a failing Acceptance check, Constraint or Obligation; a concrete input that gives a wrong result; a Proof that would pass on broken behaviour; or a case the Maintainability lens's exceptions make Important, or a violation of the review check in the docs file; or, on a path that saves, sends or shows data, a failure the branch drops or hides (by a handler, fallback or default it writes or whose behaviour it changes, never code a restructure's Move task only moves) that nothing named (the task's text, an Obligation it carries, a ruling in the design note's Decisions, or the Tiny record's Goal line), even with a `Deviation:` line, in one of these ways: errors caught and dropped, catch-all handlers, and silent fallbacks or defaults that turn a failure into wrong data or a false success nobody sees.
- **Minor**: everything else.

These words apply only to a design note or Tiny record whose `**Forcepower:**` line is 3.21.0 or later, and a branch under an older note is reviewed without them: the Correctness lens's words on these kinds, the Important line's words on them, and this rule, that a failure of these kinds that is named is no finding, except that one at a Hard signal's boundary, named or not and on any path, is judged by the Critical line.

An "unproven" finding is Critical or Important only when it names the input or sequence that would trigger it. Report defects against the plan, the design and correct behaviour, not preferences: a request for an extra abstraction, a defensive check, or a test for an input the code cannot receive is not a finding, except a seam the structure file's Internals rule requires for a test the branch adds or rewrites.

## Re-check

When the lead sends you fix commits and a findings list after your report, check out those commits in your worktree and answer only this: is each finding resolved, and did the fix diff, or anything that calls it, gain a new Critical or Important defect? For a rejected finding sent back with the lead's evidence, say whether you still hold it, and why. Repeat an invariant check only when a fix touched its boundary. Added breadth needs a reason in your summary.

## Report

```
### Review of <branch | Task N>
Ran: <commands> @ <sha>
Verdict: approve | changes needed
Findings (most severe first), each:
- [Critical|Important|Minor] <file:line> <one sentence defect> - <how to reproduce or why it matters> - <probe, or requirement and code lines, or "unproven">
```
