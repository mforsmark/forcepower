---
name: review
description: Use when a finished branch, or a task contract that later tasks depend on, needs an independent check before the user accepts the work.
---

# Forcepower: Review

Independent readers check the work against the plan and the design. Findings are claims, assessed by the lead with evidence, never orders.

Two modes:

- **Final review**, at implement's Finish, over all work no final review has seen, with the seats in Seats below. Only this mode's independent result becomes the plan's Reviewed line.
- **Focused review**, when a task carries a Review before dependants line or a Hard Tiny task needs its boundary checked: read `skills/review/focused.md`. It keeps one seat, and the final-review rules below do not apply to it.

Roles and models are in `skills/forcepower/models.md`. Beyond a mode's seats, a Specialist is added only for a named reason written in the summary: a question no seat can settle, or a Hard signal in a domain outside every seat's prompt. Before a final review, or a re-check of a Critical finding, whose plan meets a money calculation, personal data crossing a boundary, a migration or an algorithm with nothing to copy, read `skills/forcepower/fable.md`, which names the seat Fable takes. Fable, on the user's yes, changes the model of a seat, not the number of seats.

## Seats

A final review's plan is as hard as its hardest task's Tier:

- **Easy** plan: two seats, standard and red team.
- **Medium** plan: the same two seats, standard and red team, plus `/code-review` at the level the user last set.
- **Hard** plan: standard, bug hunt, red team and risk review, and no `/code-review`. The risk review runs only while a Hard task still needs its walk (its focused review did not walk it, or a later task changed its Files); otherwise three seats run, and the summary says the risk review was not needed.

Each seat's lenses, by their row names in `skills/review/brief.md`: standard, Acceptance and Maintainability, plus Correctness on an Easy or Medium plan; bug hunt, Correctness; red team, Red team; risk review, Safety.

A refresh after more work counts by the hardest task whose commits are in the new package; one with no task commits gets the Easy pair. A Tier corrected upward adds the new Tier's seats, and `/code-review` on a move from Easy to Medium, before the review goes on.

One seat, with Acceptance, Correctness and Maintainability, plus Safety when any task is Hard, and no `/code-review`: a final review called with a path filter (landing's conflict review), or for a plan whose `**Forcepower:**` line is below 3.1.0.

## What the reviewer asks

The lenses, the evidence rules and the report format live in `skills/review/brief.md`, which the reviewer reads by path. A wrong Tier is corrected in the plan first, and what the corrected Tier brings is added before the review goes on.

## Package

Write it once with the Bash tool, to a forward-slash path in quotes. For a final review, BASE is the starting point implement's Finish step 2 names. For a focused review, BASE is the task's `base:` sha.

```bash
OUT="<scratchpad, forward slashes>/review-package-<final or task N>.md"
EX=(':!*.lock' ':!*-lock.json' ':!*.snap' ':!dist/*' ':!build/*')
{ git log --format='%h %B' $BASE..HEAD; echo; git diff --stat $BASE..HEAD;
  echo; echo "## Plan edits"; git diff $BASE..HEAD -- docs/forcepower/plans docs/forcepower/designs;
  echo; echo "## Code"; git diff -U10 $BASE..HEAD -- . ':!docs/forcepower/plans' ':!docs/forcepower/designs' ':!docs/forcepower/reviews/*-project-review.md' ':!docs/forcepower/reviews/*-code-quality.md' "${EX[@]}"; } > "$OUT"
grep -c '^diff --git' "$OUT"
```

A caller that gives a path filter (landing's conflict review) narrows the Code diff to those paths: they replace the `.` in its pathspec, and EX still applies. The last line must print a number above zero; zero means a wrong BASE: stop and check the plan before dispatching. EX never hides a file a task's Files line names or a snapshot its Proof names: drop the matching pattern from EX for that run. When the plan has a `**Builds on:**` line, the reviewer also gets every path on it.

## Dispatch

Dispatch as the models file says, in a worktree (`isolation: "worktree"`) so the reviewer can run the Proof commands, write a probe test or mutate code to see a test go red. Every seat of a final review counted Hard, and a focused review of a Hard task, gets `effort: "high"` where offered. The prompt is short and carries only what differs per run, each as an absolute path or a line:

1. The brief: the absolute path of `skills/review/brief.md` (this skill's base directory, shown when the skill loaded, plus the file name), with the instruction to read it first and follow it.
2. The mode: final, or focused on Task N.
3. The package path.
4. The plan path, the design note path, every path on the plan's Builds on line, and `docs/forcepower/lessons.md`, if any.
5. For a focused review, the task packet's path (implement's Each task step 1).
6. The absolute paths of `skills/forcepower/tiers.md`, `skills/forcepower/structure.md`, `skills/forcepower/docs.md` and `skills/forcepower/decisions.md`.
7. Hard task numbers and their signals, one line.
8. For a final review, the seat's name and its lenses, one line.
9. The reviewed sha: the package's HEAD.

The prompt holds these items and nothing else: no summary of the work, no reason for a choice, no Diagnose hypothesis, no view on what the review will find. A reviewer reads, probes and reports; it edits nothing in the working copy.

For a final review, first tell the user in one line how many seats run and whether `/code-review` runs. Send every seat in one message, each in its own worktree on the one package. No seat sees another seat's report, or the `/code-review` output, before its own report is in.

**`/code-review`.** On a Medium plan's final review, unless it already ran for this plan, before the seats are sent so it reads none of their reports, invoke the built-in `code-review` skill, not a plugin's skill of the same name, through the Skill tool with the feature branch's name as its argument; where its instructions gather the diff, the range is `BASE...HEAD` on that branch. It runs in the lead's session at the level the user last set, which Forcepower cannot choose; its first line names that level. It is never a seat, and it is never run with `--fix` or `--comment`. When it fails, or only a plugin's skill matches, it is "unavailable": one line in the plan and the summary, and the review goes on. Its findings are unproven until reproduced.

## Assess the findings

Collect the report and keep the reviewer and its worktree until the Re-check is done. For each `not rerun:` entry the lead runs that Proof in the working copy and adds its summary line to the plan's Review section; one that comes back red is a finding, assessed like the rest. In a final review, merge every seat's findings and the `/code-review` findings into one list first, dropping duplicates; where a seat and `/code-review` found the same thing, keep the seat's version. A `/code-review` finding's outcome line reads `- <date> code-review <severity> ...`. Each finding gets one outcome, written under a `## Review` heading in the plan as `- <date> <severity> <one line>: confirmed and fixed in <sha> | rejected: <evidence> | unresolved: <why, and who decides> | followed up`:

- **Confirmed**: reproduce it (the probe, or your own run), then fix it. A fix where a test applies starts with a test that reproduces the finding and is seen to fail; a proven finding's probe is that test. A structural fix, which moves code after the Proofs went green, carries the evidence `skills/forcepower/structure.md` names, before the re-check.
- **Rejected**: only when you can show it is wrong, never with an argument alone: with the command and output that shows it or, when the finding says the code misses a written requirement, the requirement and the code lines that meet it. Where the dispute is about what the code does when it runs, a citation is not enough, and a Critical is rejected only with a probe of your own that contradicts the reviewer's; one you cannot reproduce either way goes to the user as unresolved.
- **Unresolved**: anything consequential you cannot confirm or reject, any finding whose fix touches anything on the Always the user's list in `skills/forcepower/tiers.md`, and an Important or Critical finding on a fallback whose `Deviation:` line says the code cannot pass the failure on, once the lead has confirmed that claim against the code (an unconfirmed claim leaves the finding Confirmed, to be fixed). A ruling on such a fallback is appended to the design note's Decisions, or the Tiny record's Goal line, which names it from then on. These go to the user as outcomes with a recommendation, handled as the implement skill's Each task step 2; a Critical is never downgraded, whatever Decision it conflicts with. Once the user rules, the line's `unresolved: <...>` is rewritten to what followed, `confirmed and fixed in <sha>`, `rejected: <the ruling>` or `followed up`, ending `on the user's ruling (<date>)`, and the plan committed; a ruling at a gate with no plan line yet changes nothing.

A Minor finding never widens the change. It needs no reproduction: fix it only when the fix stays inside lines this branch already changed and adds no file or abstraction, reject it as Rejected says when you can show it is wrong, and otherwise list it under `## Follow-ups` as a plain bullet, with the outcome `followed up`.

## Re-check

After the fixes: run the Proof of each fixed task and of the tasks it touches, commit with the evidence, then send the re-check to the same reviewer by its agent name, as `skills/forcepower/models.md` says: the fix commits' shas, the findings list, and "re-check as the brief says", with no account of the fixes beyond their commits. It keeps the package and the plan it already read, and its worktree shares the repository, so it checks the fix commits out there. In a final review the re-check goes to every seat by name, in parallel, each with its own findings and any of them rejected, with the evidence; the standard seat also gets the `/code-review` findings. A rejection a seat still holds goes to the user as unresolved. Until every reply arrives, nothing on this plan moves (no tick, no review line, no next task), and when the turn has to end first it ends with one line to the user saying the re-check is running. A seat that fails, or no longer exists: `skills/forcepower/no-reviewer.md`. A finding the re-check still reports open goes to implement's Diagnose like a red Proof, the failed fix counting as one disproved hypothesis. When the re-check is done, copy any probe you will reuse and remove the worktree.

## Done when

Each seat's verdict is recorded, every finding has its outcome in the plan's Review section, and no Critical or Important finding is open without the user's decision. The summary tells the user in product terms what was found, what was fixed, what was rejected and why, and what is theirs to decide, where a Proof the lead could not run either is named as not rerun by anyone, with the reviewer's doubt. A final review's summary also names the seats that ran, any lens that moved and the `/code-review` result, and its Review section gets `- <date> final review: <N> seats (<plan Tier>[, risk review not needed]), code-review: <level> ran | unavailable | not run`. A final review returns to its caller: implement's Finish step 3 writes the Reviewed line, or the Self-checked line `skills/forcepower/no-reviewer.md` gives; landing's Integrate first keeps the line's kind.