---
name: plan
description: Use when a design is agreed and the work spans more than one sitting or more than a couple of files - before writing code.
---

# Forcepower: Plan

A plan is a contract between tasks, not a transcript of the code. Prose; code only for an exact constant, schema, wire format, regex or algorithm, five lines not fifty. It records deliverables, binding constraints, the interfaces tasks share, and the proof each task owes.

Save to `docs/forcepower/plans/YYYY-MM-DD-<topic>.md`. The file is the ledger for the whole life of the work: its path never changes, a task keeps its number, and a task added later is appended, never inserted. About ten tasks is the comfortable size; a plan may run longer when the tasks are small and the dependencies are clear. Split a design only around outcomes that can ship alone or dependencies that make the rest wait, never to meet a count: when a design does need that, write no plan, tell the user in one line, and invoke `/forcepower:brainstorm` in split mode with the note's path. Never drop an Acceptance check to make a design fit; that is the user's choice, made in the split.

## Header

```markdown
# <Topic> plan

**Design:** docs/forcepower/designs/<file>.md
**Forcepower:** <version: the one in the `.claude-plugin/plugin.json` beside this plugin's skills folder, never the design note's>
**Builds on:** <the design note's Builds on line verbatim; omit when the note has none>
**Goal:** <one sentence>
**Constraints:** <the design note's Constraints, verbatim, one line each; "none" if the note has no such section>
**Obligations:** <every line of the design note's Data, Failure modes, Rollout, Privacy and security and Follow-ups taken sections, verbatim, each followed by "-> Task N" where N is a plan task, never a review fix; omit when the note has none of these sections>
**Branch:** feat/<topic>
**Branched from:** <default branch> @ <sha, from the design note's Branch line>
**Test suite:** <the command(s) that run every test in the repo, one per line, each once>
**Baseline:** <the Test suite's summary line, from the design note's Branch line>
**Code checks:** <the code checks found when the branch was made, in the form item 2 of `skills/forcepower/checks.md` gives; "none" when none were found>
**Run:** <how to start the app locally; "ask" if the repo does not document it>
**Decided while planning:** <choices the design left open that are not on the user's list (below), one line each; omit if none>
**Plan review:** <the record line from `skills/forcepower/review-rounds.md`, written by Plan review>
**Approved:** <"by design, <date>" when every choice above is covered by the approved note; else the date the user said yes>
```

Later stages add `**Chain:**`, `**Test time:**`, `**Reviewed:**` or `**Self-checked:**`, `**Accepted:**`, `**PR:**`, `**Awaiting merge:**`, `**Landed:**`, `**Parked:**`, `**Blocked:**` or `**Abandoned:**` lines here, a `## Review` section for findings and their outcomes, and a `## Follow-ups` section at the end.

Never put in Decided while planning anything on the Always the user's list in `skills/forcepower/tiers.md`: ask the user before planning goes on, and append the answer to the design note's Decisions.

**Missing runner.** When a task's layer has no test runner in the repo and its Proof is not a build, static or visual check, ask the question in At planning in `skills/implement/no-test-runner.md` once before the yes. Either way, the plan takes the ask-for-a-yes ending below.

**Red Baseline.** The lead records each failing test as `- Known failure: <test or summary line> (Baseline)` under Follow-ups, with one line in the read-back; the suite must not get worse than it. Ask before planning goes on only when a failing test covers a Hard signal or a file the plan changes: fix it first as its own Tiny change (recommended), or record it as a known failure.

**Old code-check errors.** A design note whose Branch line lacks the code checks ending first gets it: the plan stage finds and runs the code checks as `skills/forcepower/git.md` does and adds the ending to that line. When the design note's Branch line gives a count, Task 1 is the clear task and the plan takes the ask-for-a-yes ending, as item 2 of `skills/forcepower/checks-clear.md` says.

## Each task

```markdown
## Task N: <deliverable>

**Tier:** Easy | Medium | Hard (<signal>)
**Files:** <create/modify, exact paths>
**Delivers:** <2-4 sentences: the behaviour this task adds and the edge cases it must handle>
**Needs:** <the names from earlier tasks' Exposes lines this task uses, by task number; omit if none>
**Exposes:** <names, full signatures and types later tasks rely on; omit if none>
**Proof:** <the check that demonstrates the behaviour: a test command and the behaviours its tests cover with one input each that must be rejected or fail; or, for wording, configuration or visual work, the build, static or visual check that shows it, and why that is the better evidence; never a source-text check of code as `skills/forcepower/structure.md` defines it, except a guard test the note's `Guards:` line names, for the fact it guards (for a plan with no design note, a guard is named in Decided while planning instead): a wiring fact is proved by exercising the path that wires it; or, for a Pin or Move task, the Proof `skills/forcepower/restructure.md` gives; or, for a documentation task or a documentation restructure's Pin, Move or Delete task, the Proof `skills/forcepower/docs.md` gives (for the restructure's tasks, `skills/forcepower/docs-restructure.md`)>
**Review before dependants:** <one sentence, only when a later task's correctness rests on this task's Exposes and the contract is uncertain or consequential; omit otherwise>
- [ ] done
```

A task is one coherent change with its own proof, in dependency order. Its Needs line is all its writer and reviewer get from earlier tasks. When the design note has an `**Acts on:**` line, its tasks follow `skills/forcepower/restructure.md`.

A task that calls an external service (a cloud API, a payment or email provider, a map service) must have a Proof test that runs against a recorded real response from that service, not only against a mock the implementer wrote. The plan names where the recording comes from (an existing fixture, the provider's documented example, or one call in a development account made during the task), and the fixture says which kind of evidence it is.

A test on a Files line follows the Internals rule in `skills/forcepower/structure.md`; a test that needs a seam has the task add it to the module and list it on Exposes.

When the design gives a fresh session something to know (a command, a path, a flag, an environment variable, a "never do X") or long-form detail to keep, the plan has one documentation task shaped as `skills/forcepower/docs.md` says, and never a second.

## Tiers

Set each task's Tier from `skills/forcepower/tiers.md`, which also says how uncertainty is marked: read it before writing the first task. A Hard task's Delivers and Proof follow `skills/forcepower/decisions.md`.

## Self-review

Read the design against the plan:

1. Every Acceptance check in the design maps to a task's Proof, including the checks that cannot be exercised by hand.
2. Every Obligations line names the task whose Delivers or Proof covers it.
3. Every name in an Exposes block is used later with the same signature, not only the same spelling, and every Needs line names a task that exposes it.
4. Every task has a Tier line, every task that meets a Hard signal says Hard, and every Hard task names its signal.
5. For every Proof, name one change to the code that would break the behaviour it covers and the listed input that then fails; rewrite a Proof that has none.
6. Every path on a Files line exists or is created by that task or an earlier one, and every existing test that pins something a task changes is on that task's Files line.
7. Every value, message, name and format a task must settle is given in its Delivers or Exposes, or named there as the implementer's choice.

Fix inline. A question neither the design nor the code can answer (how a provider really behaves under a condition, what a regulation requires of a field) goes to one Specialist before the plan is finished, with the inputs `skills/forcepower/models.md` lists. Record the answer with its sources as a Decided while planning line, or bring it to the user when it touches a choice that is theirs; it is not review evidence. When no Specialist can run, answer from the same sources yourself and say so.

## Plan review

After Self-review and any Specialist, follow `skills/forcepower/review-rounds.md` with the brief `skills/plan/plan-brief.md`, whose absolute path is this skill's base directory (shown when the skill loaded) plus `plan-brief.md`. The three lenses, in order, are "Does every promise have a proof?", "Are the risky tasks guarded?" and "Will the tasks fit the code and each other?". The size and Architect signals come from the design note as that file's Seats section says; the Hard signal is any task whose Tier is Hard. A fix that would change the design note's Decisions is for the user. When the review ends, write the record line as the plan's `**Plan review:**` header line. A plan that reaches this stage's gate with no `**Approved:**` and no `**Plan review:**` line, as after an interrupted session, runs Plan review first.

## Done when

The plan is saved on the feature branch the brainstorm stage created (if none exists, create it as `skills/forcepower/git.md` describes), committed by exact path: the plan and, when it changed, the design note, nothing else.

Tell the user, opening with "What the review changed" (`skills/forcepower/review-rounds.md`), the plan's path (the one file name allowed here), what each task gives them in one line, which tasks are Hard and why in product terms, and each Decided while planning line as what it means for them; this read-back carries no sha, branch name, file name, function name or test count. When the Code checks line is `none`, the read-back says in one line that the project has no code checks; when every code check is listed as not run, the read-back says instead in one line that they were found but none can run here.

Then one of two endings. When every choice the plan makes is covered by the approved design, the Decided while planning lines are all cheap to undo, and Plan review left no question for the user, the design's yes already covers the plan: the Approved line reads "by design, <date>", the Decided while planning lines are appended to the design note's Decisions, both are committed by exact path, and the plan is approved without waiting. When the plan had to ask the user anything, Plan review left a question for them, or Decided while planning holds a line the user might reasonably want to see first, ask for a yes, with the review's questions first, each with its recommendation, and their answers appended to the design note's Decisions; on it, add the `**Approved:** <date>` line, append the Decided while planning lines to the design note's Decisions section, and commit both by exact path.

An approved plan of up to four tasks, whose design the user did not have to correct twice on the same point, starts here: the read-back ends with "Starting now; say stop to change anything" (or follows the yes), and `/forcepower:implement` is invoked. Any other plan starts in a fresh session, so the design conversation does not travel with the code. With the start tool, on either approval route, and when the design was not corrected twice on the same point, this session drives, as `skills/implement/chain.md` says: the read-back ends "The plan is saved and approved. The build starts now in a fresh session, in the same permission mode as this session, and runs to the end of the plan by itself, a fresh session every four tasks. You hear one line here for each finished task, and one if it needs you; say stop here to halt it.", and the first start is made only in a turn the user began; on a turn the app began, the read-back ends with that file's go-to-start line instead. Once the build has started, "go" there is that file's re-check, and a driving session compacted follows that file's Compacted. Otherwise the read-back ends with "The plan is saved and approved." and the handover at Task 1, as `skills/implement/handover.md` gives it, card included, and the stage ends. From a session on Fable that handover sends the build to Opus, as that file says. A plan short enough to start here starts here on whatever model the session has. "Go" invokes `/forcepower:implement` here, as that file's Go on here allows. A session compacted after this handover follows that file's The id is lost before anything else.
