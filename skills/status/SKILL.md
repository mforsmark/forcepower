---
name: status
description: Use when the user asks where the work stands, what is open or what waits on them. It changes nothing, and is never started on the lead's own initiative.
---

# Forcepower: Status

Where the work stands, read from the plans, design notes and vision file as they are, and printed in the chat as one message. This skill only reads and prints: it makes, moves or removes no file, commit or branch, saves no status page, never fetches, pulls, checks out or stashes, and never calls the host. It is not a stage, starts no work, chooses no next step and dispatches no agent.

## Where to read

Every local branch (`git for-each-ref refs/heads`) and the working copy of the checked-out branch, for `docs/forcepower/plans/*.md`, `docs/forcepower/designs/*.md` and `docs/forcepower/project.md`.

- **Which copy counts.** When several branches hold a plan's path, the copy that counts, and whether the plan is open or closed, is as Find the state in `skills/forcepower/SKILL.md` says, its closed-everywhere sentence first: a copy with a closing line on the default branch or on the plan's own Branch is the one that counts. The plan's `**Branch:**` line is read from the default branch's copy when it has one, else from the newest copy. When the plan's own Branch does not exist locally: the default branch's copy, else the copy on the branch whose last commit touching the file is newest (`git log -1 --format=%ct <branch> -- <path>`). The default branch is found as `skills/forcepower/git.md` says, without the fetch or pull; where that file would ask, the checked-out branch stands in and nothing is asked. For reading its Follow-ups, a plan is **closed** when a copy on the default branch or on its own Branch has a Landed or Abandoned line, a parked one not; a closed plan's Follow-ups are read from the default branch's copy when the local default branch holds the file, otherwise from the copy that counts, and the Follow-ups section names the copy they were read from. A design note or the vision file follows the same order: the checked-out branch's copy, else the default branch's, else the newest.
- **Uncommitted.** The checked-out branch's files are read from the working copy as they are on disk, uncommitted changes included; a file on no branch but present there is read too.
- **A detached checkout** reads the working copy and every local branch as usual.

## What to read

Lines found by search with line numbers (`git grep -n` on a branch, a file search on the working copy), never a whole plan or note. The same search lists every `## ` heading, and a line belongs to the nearest heading above it; that is what "under" means below.

From each plan:

- its first `# ` heading; the text without a closing " plan" is the plan's **name**;
- the header lines `**Goal:**`, `**Design:**`, `**Forcepower:**`, `**Branch:**`, `**Plan review:**`, `**Approved:**`, `**Chain:**`, `**Test time:**`, `**Reviewed:**`, `**Self-checked:**`, `**Accepted:**`, `**PR:**`, `**Awaiting merge:**`, `**Landed:**`, `**Parked:**`, `**Blocked:**`, `**Abandoned:**`;
- the number of `## Task N:` headings (the total) and of lines starting `- [x] done` (done);
- under `## Review`, the lines holding `: unresolved:`, the outcome a finding left for the user has; a line that only mentions the word is not one;
- under `## Follow-ups`, each line starting `- ` except one starting `- Note:`, a `- Known failure:` line included. A Follow-up is **handled** when it ends with a mark, after one space: `[done YYYY-MM-DD]`, `[done YYYY-MM-DD by <text without "]">]` or `[dropped YYYY-MM-DD]`, with nothing after the closing bracket but whitespace. Every other Follow-up is **open**.

From each design note: `**Goal:**`, `**Forcepower:**`, `**Branch:**`, `**Abandoned:**`, and its Builds on text in either form, a `**Builds on:**` line or the lines under a `## Builds on` heading. A note builds on Milestone N when that text holds `project.md, Milestone <N>` with no digit after it; an earlier milestone's note and plan paths listed beside it are not a match.

From the vision file: the numbered lines under the heading that holds the word Milestones.

A plan's **date** is the date in its file name; newest means by that date, then by file name: of two plans with the same date, the one whose file name sorts later is newer.

## A plan's state

The first that matches:

1. an Abandoned line: counted only, and its Follow-ups are not counted;
2. a Landed line: counted, the newest named;
3. a Parked line: "parked <the date on that line>";
4. a Blocked line: "blocked: <everything on the line after its label>";
5. a PR or Awaiting merge line: "waiting to be merged, as last recorded (/forcepower checks and records a merge)";
6. an Accepted line: "landing interrupted";
7. one or more tasks and every one ticked: "ready for you to try and accept"; a plan with no task headings never counts as all ticked and shows "0 of 0";
8. no Approved line: "waiting for your approval" when it has a `**Plan review:**` line, else "being planned", which is listed under In flight only;
9. otherwise "in progress", or "a chained build is running" when it has a `**Chain:**` line.

A plan with no `**Goal:**` line and none of the lines of states 1 to 3 is listed under In flight by its file name as "could not be read", and the rest of the view is shown.

A design note that no plan's `**Design:**` line names and that has no Abandoned line is "designed, not yet planned" when it has a `**Branch:**` line, and "being designed" when it has none.

A milestone is **landed** when the plan of any note that builds on it is Landed, **in flight** when such a note exists and none of their plans is Landed, otherwise **not started**. A note with an Abandoned line, or whose plan has one, does not count.

## Print

One message, in this order. A section with nothing in it is left out, except the first. Every plan or note is a link written from the repository root; one whose file is not in the working copy is written as its file name without a link, followed by "(on branch <branch>)", wherever the view names it, by link or by name.

1. `Status of <repository folder name>, from this computer's copy, <date>`
2. `**Waiting on you**`: the plans in states 4 to 8, in that order of state, each as its In flight line; then, for each open plan with a `: unresolved:` line and no Accepted line, its name as a link and "a review finding was left for you; it may already be answered". With none of these, print no heading, only the line `Nothing waits on you.`
3. `**In flight**`: every plan in states 4 to 9, those above included, oldest first, each `<goal> - <state>, <done> of <total> tasks - [<plan file name>](<path>)`; then each note without a plan, with its goal, its state and a link to the note, and no task count.
4. `**Parked**`: each parked plan's goal, its state and its link.
5. `**Milestones**`, only when the vision file exists: each `<N>. <the milestone's line> - landed | in flight | not started`.
6. `**Test suite**`, only when the newest line opening `**Test time:**` holds `grown slow`; newest by the date on the line, then the plan file's first commit, skipping plans with an Abandoned line and any line whose label is not followed by a whole number, ` s, ` and a date; a plan's first line left counts. It reads `The suite took <time> when [<name>](<path>) was finished, grown slow from <time>.`, then, for an ending `tidy proposed`, `tidy declined` or `tidy agreed`, `A tidy was proposed and not answered.`, `You said no to a tidy.` or `A tidy is agreed.` Times are in minutes and seconds.
7. `**Follow-ups**`: `<open> open across <count> plans, <handled> handled.`, where count is the plans with one or more open, landed plans included, and handled counts the handled ones of every plan whose Follow-ups are counted; then one line per such plan as `[<name>](<path>): <open>`; then the full open bullets of the three newest such plans, each group under its plan's name, not linked. With none open, only the first line; with no Follow-ups at all, the section is left out.
8. `**Finished**`: `<N> plans landed; the newest is <name>, <date>.` ("1 plan landed" for one), with ` <M> abandoned.` when any; with none landed, only `<M> abandoned.`
9. `To continue the work, run /forcepower.`

**Nothing to show.** Not a git repository, or no plan, design note or vision file on any branch or in the working copy: print only `No Forcepower work here yet.` and `To start, run /forcepower.`
