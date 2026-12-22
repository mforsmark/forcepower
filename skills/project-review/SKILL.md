---
name: project-review
description: Use only when the user explicitly asks for a review of the whole project, not of one branch or plan. Never start or offer it on your own initiative.
disable-model-invocation: true
---

# Forcepower: Project review

A review of the whole project against its vision, run only when the user asks. Five seats, each a reviewer in its own worktree on the project's default branch, read the code, tests, notes, plans and history; one measures test strength by planting small bugs. The lead checks their findings and writes one report whose problems become proposed pieces of work. Nothing in the project changes but the new report file: no code, test, note, plan or branch, and nothing is fixed. It is not a stage, and it starts none.

## Start

1. Record the **Start lists** in the scratchpad: `git status --short`, `git worktree list --porcelain` and `git branch --list`.
2. The **copies check**, in its own message: each worktree on the Start lists whose branch, without `refs/heads/`, starts `worktree-agent-`, or whose path ends in `.claude/worktrees/agent-<id>` with no branch checked out, is a reviewer's copy, left by another review running now or by one that failed or was stopped. With none, say nothing. Otherwise name each by path, with `git worktree remove --force --force <path>` and then `git branch -D <branch>` for the user to run, the branch of a copy with none checked out being `worktree-agent-<id>` when the Start lists hold it, each on its own, saying it may belong to another session and is removed only when no session is using it. Say that running alongside another review skews the test timing and the code-quality check's "already proposed" marks, and ask whether to go on or wait. Wait, or no answer, ends the run here with nothing left behind; the user starts it again later. This step removes and changes nothing itself.
3. Find the default branch as `skills/forcepower/git.md` says; an `origin/HEAD` naming a branch that no longer exists counts as absent. Fetch when a remote exists; never pull, check out or merge in the working copy, whatever branch or open plan it holds. The **reviewed sha** is `origin/<default>` when it exists, else the local default branch. When the fetch fails, the last fetched one is reviewed and the report says so.
4. Find the **vision** at the reviewed sha (`git ls-tree -r --name-only <sha>`): `docs/forcepower/project.md`, else the README, CLAUDE.md and the Goal lines of the design notes.
5. Find the **test commands** at the reviewed sha: every command on the newest plan's `**Test suite:**` line, else the repository's scripts and docs.
6. When the vision names people's personal details, payments or signing in, ask in its own message, before Timing, whether the security seat runs on Fable, which costs more per message; no answer means Opus. Ask once per review; the answer holds for it. The project review does not read `skills/forcepower/fable.md`.

## Areas

Split the project at the reviewed sha as `skills/project-review/areas.md` says. When that gives one area, at or under the limit or with no code files, there is one bug seat, as today, and no area file. Otherwise write each area's files, relative to the repository root, one per line, to a scratchpad file of its own, its **area file**, and each area gets its own bug seat.

## Timing

Say "Timing the tests in a copy of <default> first." and dispatch the test-strength seat alone for its timing run, as Dispatch says, with the test commands in place of the timing lines and count. It returns the time of one run (its third), the three runs' summary lines, the commands it ran, the tests left out with why, and the tests that failed in any timing run. Remove its worktree and branch as Cleanup says once it has returned.

When nothing could run, or the timing seat fails twice, test strength is "not measured", with why, no test-strength seat runs, and Dispatch sends the other seats. Otherwise the timing run gives t, its time of one run in seconds. Work out the test-strength seats for a count of 30 as `min(3, ceil(count × 2 × t / 1200 seconds))`, never under one and never more than the code files there are to plant in, so each seat's share is about 20 minutes of runs. When one seat's share, at two runs per bug, still comes to over an hour, ask the time question before Dispatch; it is the user's, like anything on the Always the user's list in `skills/forcepower/tiers.md`. Name that time and the tests left out with why, say the times were measured with nothing else running and will stretch while the other reviewers work, and offer: as many planted bugs as fit in an hour per seat, never fewer than 10 in all (recommended), or all 30. The answer is the count, and a smaller count works the seats out again, the question not asked again; otherwise the count is 30.

Share the count among the seats as evenly as it goes. With two or more, divide the code files among them, test files left out, so no file is in two parts: by area when there are at least as many areas holding code files as parts, the areas with the most commits in the last 12 months spread across the parts, else by file. Write each part's files, relative to the repository root, one per line, to a scratchpad file of its own, its **part file**.

## Dispatch

Say in one line how many reviewers run, a line that names each area when there are areas: one bug seat per area, or one; the test-strength seats, none when test strength is not measured; and three more: security, structure, tests and readability, and history. Then send them in one message: the bug seats; security; structure, tests and readability; the test-strength seats; and history. Each area's bug seat is named "bugs and data safety: <area>"; a single one, "bugs and data safety". Test-strength seats are named "test strength <k> of <n>" when there are two or more; a single one, "test strength". Each is a Reviewer as `skills/forcepower/models.md` says, with `isolation: "worktree"`; the security seat runs on Fable after a yes to Start's question. The prompt carries only these, each an absolute path or one line:

1. The absolute path of `skills/project-review/brief.md` (this skill's base directory plus the file name), to read first and follow.
2. The seat's name, and "timing" for the timing run.
3. The reviewed sha.
4. The vision paths, relative to the repository root, read inside the seat's worktree.
5. For the test-strength, bugs and data safety, and security seats, the absolute path of a scratchpad file holding the timing lines, and the count, which for a test-strength seat is its own share.
6. The absolute paths of `skills/forcepower/tiers.md`, `skills/forcepower/structure.md`, `skills/forcepower/sizes.md`, `skills/forcepower/docs.md` and `skills/forcepower/decisions.md`.
7. For the security seat only, the absolute path of `skills/project-review/security.md` (this skill's base directory plus `security.md`).
8. For an area's bug seat, the absolute path of its area file; for a test-strength seat when there are two or more, the absolute path of its part file.

Nothing else: no account of the project, no view on what the review will find. Keep each dispatch result's worktree path and branch, when it names them, for Cleanup.

## A seat that fails

A seat that returns nothing, returns a report without its `### Project review:` heading, whose worktree is not created, or that no longer exists is sent once more; a security seat on Fable that declines the work or returns no `### Project review:` heading gets its one resend on Opus. When it fails again, its part of the report says "not measured" and the read-back says which part, and why. When an area's bug seat fails again, that area is "not measured" for correctness and data safety, and those two scores cover the other areas and say so. When a test-strength seat fails again, its part's bugs are left out of the total, which is reported as measured, with its part named; when every test-strength seat fails, test strength is "not measured". For these seats this replaces models.md's pointer to `skills/forcepower/no-reviewer.md`: no part moves to another seat, and the lead never stands in. The model chain in models.md's Fallback still applies, and a seat that ran on a smaller model is named in the report. When every seat fails, no report is written, the user is told, and Cleanup still runs.

## Assess

Keep every seat and its worktree until assessment is done; each seat leaves its worktree changed, as the brief says, since Claude Code removes an unchanged one itself. Read every line a seat cites, at the reviewed sha (`git show <sha>:<path>`), except a line holding a secret or personal data, whose file is never printed whole. Merge duplicates. Reproduce each Critical or Important bug by running the seat's own failing test, or for a test that passes on broken behaviour by repeating the seat's probe and reverting it, in that seat's worktree, as `skills/review/SKILL.md` does, never in the working copy, and as the brief's Test environment says, with the same variables unset: those the `Unset for tests:` line of the seat whose worktree it is names, and any it set to point nowhere set the same way. When Claude Code already removed that worktree, use another seat's that ran tests; with none, and for one that does not reproduce, the bug is reported as unproven. A security weakness is reproduced as a bug is. A secret or personal data is confirmed by searching its commit and path for its kind, printing only line numbers, never the line; a package by running the audit again in the security seat's worktree, only when the lockfile shows every package came from its public source; a setting by its file and line at the reviewed sha, one holding a secret as a secret is. Fix nothing. Check the planted total against the count: the planted total is the sum of the test-strength seats' totals, a failed seat's part left out; a different total stays as measured. Correctness and data safety are each scored once, from all bug seats' confirmed findings. The lead may move a seat's score to match the confirmed findings by the brief's Scores. A Critical the lead could not reproduce is unproven, whoever raised it, and caps its dimension's score at 2. Only a Critical shown wrong lets a score rise past 2 under that cap, and that Critical is dropped. Map each history pattern to the Forcepower rule behind it by reading the installed plugin's skills folder (this skill's base directory's parent), naming the `**Forcepower:**` line of the plan it came from.

## Report

Write `docs/forcepower/reviews/<YYYY-MM-DD>-project-review.md` in the working copy and leave it uncommitted. When that name is taken, in the working copy or by any commit (`git log --all -1 -- <path>`), use `<YYYY-MM-DD>-<N>-project-review.md` with the lowest free N from 2.

- First, when there is no vision file, say so and name what stood in.
- Header: `**Reviewed:**` the default branch at the reviewed sha, written as its full 40-character sha, the Forcepower version as `Forcepower <x.y.z>` (from `.claude-plugin/plugin.json` beside the installed plugin's skills folder), and what was read in full and what sampled; `**Seats:**` each seat, its model, each bug seat by its area, each test-strength seat's share, any part or area not measured, and a planted total that differs from the count; `**Areas:**` each area with its lines, as `<area> (<lines>); <area> (<lines>)`, or `one, <lines> lines` for one area; `**Assessed:**` how the findings were checked.
- Also in the header, `**Disclosure:** ask before committing on a public repository` when the report lists any finding in a security area (who may see or do what, sign-in, input, secrets, settings, logs, packages) or about personal data, from any seat, or a secret's place, or personal data's place.
- **Verdict**, two or three sentences.
- **What was measured**: the seven scores, 1 to 5 with their evidence (correctness, data safety, security, structure, tests, readability, and the stack's own practice), a score the lead changed showing "seat N, lead M: why" in its evidence, with the seat's area when there are areas; the security areas not checked, packages included, each with why; "N of M planted bugs caught", summed over the test-strength seats, with each missed bug's place, or "not measured" with why; the tests left out, with why, and the tests that failed at the start or only sometimes, as any seat reported them.
- **Findings** about the project, ranked by severity, each confirmed or unproven.
- **What works well.**
- **How the work went**: the history patterns.
- **About Forcepower**: what Forcepower itself should change, each a rule that caused a pattern, with the version.
- **Proposed pieces of work**, ranked, each one line the user can hand to `/forcepower:brainstorm`. Every confirmed Critical or Important finding is one, so is every unproven Critical, its line starting with proving it, and so is adding tests when there were none that could run. On a report with a Disclosure line, each line for a security finding says what is made safe, never how to get in.
- Last, `## Files by area`: each area's name, then its files, one per line with their line counts.

The lead's own rules for the file, which the read-back follows too: it names no person and quotes no email address from any source; it gives a secret or personal data by place and kind, never its value, and one found only in old commits by its commit; it quotes code a line at most; it writes every path relative to the repository root; the About Forcepower section holds no project path, code or finding text, so it alone can be passed on.

## Cleanup

Runs for the timing run once it has returned, and for the other seats once assessment is done or no report will be written. For each worktree a dispatch result named:

- Its branch is the one `git worktree list --porcelain` shows for that path, without `refs/heads/`, cross-checked with the `Branch:` first line of the seat's report when there is one. When the two differ, nothing is deleted for that seat and its commands go in the read-back. A worktree already gone is skipped; a branch its seat named that still exists and is missing from the Start lists goes in the read-back as a command.
- A worktree or branch missing from the Start lists gets `git worktree remove --force --force <path>` (Claude Code locks an agent's worktree, and a locked one needs both) and then `git branch -D <branch>`, each run on its own; when its folder is still there afterwards (a link inside it), the read-back names the folder for the user to delete.
- Anything on the Start lists is left alone: nothing on those lists is ever touched.
- A removal or delete refused by git or by a permission prompt becomes that command in the read-back, never retried another way.

When a seat returned nothing and its dispatch result names no worktree, nothing is deleted for it: the read-back lists each worktree and `worktree-agent-*` branch missing from the Start lists as a command for the user, saying each may belong to another session and should be run only for one this review made.

## Done when

Cleanup has run and the read-back tells the user, in product terms:

- the verdict;
- the scores and the test strength;
- every secret found, by place and kind, with "rotate it", whatever its rank, and the three most serious other findings;
- the ranked pieces of work, none started until the user picks one;
- any part not measured, the security areas not checked, and every command Cleanup left for the user.

It says that only the About Forcepower section is meant to be passed on, and that the report is saved and will be committed with the next piece of work, or, with a Disclosure line on a repository that is public or whose visibility cannot be checked, only on the user's yes. With a Disclosure line it also says that if the repository is public, fixing a finding publishes the fix's note and pull request. When every seat failed, it says no report was written.
