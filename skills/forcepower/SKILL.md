---
name: forcepower
description: Use when the user asks for Forcepower, or wants to take a feature from idea to shipped code and has not said which stage they are at. A whole-project review or code-quality check asked for in words is answered with its command, `/forcepower:project-review` or `/forcepower:code-quality`, and nothing is started or reviewed in its place.
---

# Forcepower

An idea-to-shipped workflow for a non-developer: a project start and four stages, each its own skill, each ending at a gate the user can judge without reading code. The user decides outcomes and anything on the Always the user's list in `skills/forcepower/tiers.md`; the lead handles reversible implementation detail within them. Whenever the user must choose, offer outcomes with a recommendation, never two pieces of code or two technical texts.

| Stage | Skill | Start here when |
|---|---|---|
| 0 | `/forcepower:new-project` | No repository, or one with no application code and no `docs/forcepower/project.md` |
| 1 | `/forcepower:brainstorm` | There is an idea but no agreed design |
| 2 | `/forcepower:plan` | Design agreed, work spans several files or sittings |
| 3 | `/forcepower:implement` | An approved plan file exists |
| 4 | `/forcepower:review` | A finished branch, or a contract another task depends on, needs independent eyes |

A review of the whole project is `/forcepower:project-review`, and a code-quality check of the whole project or one area is `/forcepower:code-quality`; each starts only from its typed command, so when one is asked for in words, give that command alone in a fenced block and start nothing; each runs only when the user asks, neither is a stage, and Find the state never chooses them.

Where the work stands, when the user asks, is `/forcepower:status`; it is not a stage, it changes nothing, and Find the state never chooses it.

## Find the state

Plans live in `docs/forcepower/plans/`, one file per plan, the ledger; a task keeps its number for life. Take the first open plan in this order:

1. The plan the user names, open or parked, on whichever local branch or the default branch holds it; when several hold it, the copy on its own `**Branch:**` wins.
2. The plan whose `**Branch:**` line is the checked-out branch.
3. Plans on the current branch, newest first by the last commit that touched the plan file.
4. Only when the user asks to resume something and nothing was found: every local branch.

A plan is **open** unless it has a `**Landed:**`, `**Parked:**` or `**Abandoned:**` line; those are skipped without a host call. A plan met on the way with a `**PR:**` or `**Awaiting merge:**` line and no Landed line has shipped or is waiting: load `skills/implement/landing.md` and `skills/implement/recover.md` and follow Recover, which hands back to the search and the user's request. A plan path that is closed on the default branch or on its own Branch is closed everywhere. A branch is deleted only as After the merge in `skills/implement/landing.md` says.

## Choose the next action

- A request to mark Follow-ups done or dropped, to undo a mark, or a ruling on a review finding: follow `skills/forcepower/marks.md`, then hand back. It is not new work, so it parks nothing and starts no stage, except a fix the user rules for, which Rulings hands back as work.
- New work described while a different plan is open: ask once, park the open plan (`**Parked:** <date>`, resumable by name) and start, or continue the open plan. A plan at Awaiting merge is never parked; it is Recover's. A plan with a `**Chain:**` line is never parked: say that a chained build is running, and that saying stop in the session that started it comes first, or that `/forcepower continue` asks to take it over.
- A named parked plan: remove its Parked line and continue it. One with no `**Approved:**` line and an unticked clear task first follows item 2 of `skills/forcepower/checks-clear.md`. When its Note says "on resume, once the fix has landed", first run Resume part one in `skills/forcepower/restructure.md`, and remove the Parked line only when it says go on.
- A `**Blocked:**` line: show the recorded reason and the options in `skills/implement/blocked.md`. Never silently re-run what recorded it.
- No `**Approved:**` line: stage 2, at its gate.
- An unticked task: stage 3.
- Every task ticked and no `**Accepted:**` line: stage 3, at Finish.
- An `**Accepted:**` line and no PR, Awaiting merge or Landed line: the landing was interrupted; stage 3, resuming On the yes in `skills/implement/accept.md` after its Accepted line.
- A design note without an `**Abandoned:**` line that no plan's `**Design:**` line names: stage 2, when its Goal matches the user's request.
- A repository with no application code and no `docs/forcepower/project.md`: stage 0.
- A landed plan (newest first) whose design note's Out of scope names a next milestone that no later note lists under Builds on, or a `docs/forcepower/project.md` with a Milestone no design note names under Builds on: stage 1 for the lowest such milestone, unless the user asks for something else.
- Otherwise stage 1.

Tell the user which stage you are entering in one line, then invoke that skill; each stage invokes the next itself. A task number in a handover prompt is a check, not an instruction: resume where the plan's ticks say, and when the two differ, say so in one line.