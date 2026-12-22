# Forcepower reference

This page says how Forcepower is put together: what each stage and skill does in full, the rules behind them and where each rule lives. The place to start is the [README](../README.md). What is yours to decide, Install and Update are in the README only.

## How a piece of work goes, in full

Forcepower runs each piece of work through four stages:

1. **Design.** Claude works out what you want, asking only the questions whose answers change what gets built, and surveys the code the change will touch. It writes a short design note: the goal, the decisions made, how it will work, what it leaves out, and the checks that will show it works. Reviewers check the note before you see it, and you approve it. On a Large or risky design one of the reviewers is a red team, which tries to break the design from the outside. Where other public apps already do what is being designed, Claude offers to look at how a few of them do it first, with a searcher that can only read the web, and keeps each finding with the page it came from.
2. **Plan.** Claude turns the design into small tasks, each with a risk level and the check that will prove it works. Reviewers check the plan against the design. When the plan raises nothing new, your approval of the design covers it.
3. **Build.** Claude works through the tasks one at a time. For logic and bug fixes it writes the test first, sees it fail, then writes the code until the test passes; wording and settings are proved by a check instead. Each task is committed with its evidence. Risky tasks get an extra check, such as breaking the rule on purpose to make sure a test catches it. A test that keeps failing is investigated one hypothesis at a time, never just retried, and when Claude runs out of ideas it stops and asks you. So is a test that fails and then passes when simply run again: it is never counted as passing, a fix for it counts only after ten passing runs in a row, and one that will not fail again is brought to you as failing only sometimes, with shipping it as a Follow-up among your options; for a move step in a restructure, that step is undone first and the finished steps ship. A test shipped this way is noted as failing only sometimes and does not stop later runs.
4. **Review and hand-over.** Independent reviewers check the whole piece of work against the design: a standard review and a red team that tries to break it, on every plan; on a Hard plan also a bug hunt and a risk review; and on a Medium plan Claude Code's own `/code-review` as well. On a review counted Hard, and for the focused check of a Hard task, each reviewer thinks at high effort where Claude Code offers it. Reviewers also get the project's lessons file, as a guide to where to look, and treat code comments, like commit messages, as claims to test, never as proof. Claude fixes what it confirms, but a fix that touches anything on the list in the README's What is yours to decide comes to you first. Claude then shows you what was built, where to try it and what it could not check, and tells you whether merging it will reach your users. Once you accept, Claude merges it, or opens a pull request for whoever is allowed to merge.

Some changes take a shorter or a longer route:

- **A tiny change** (one file, an obvious fix) skips the design note and the plan. Claude says in two sentences what it will do and starts. If the change touches anything risky (money, personal data, who can see or do what, and the like), it waits for your approval and gets one independent check; otherwise it is checked by Claude alone.
- **A brand-new project** starts with a short project vision (who it is for, what it must do, how it will be built), which you approve, and is then built one milestone at a time. Before its first commit, the project's `.gitignore` keeps `.env` files and Claude's local settings file out of git, while `.env.example` stays trackable. Claude also blocks itself from those `.env` files, the example excepted: it cannot open, create or change one. You make the file yourself from `.env.example`, which Claude writes with every name the app needs, and it never asks for a value in the conversation. A script, such as the app or its tests, can still read these files, and a search across the whole project can still show a line from one. The block is a change to the project's settings, so Claude Code may ask you to allow it; if it is refused, Claude tells you the files are not blocked and gives you the text to paste later.

| Skill | What it does |
|---|---|
| `/forcepower` | Router. Finds the plan you mean, reads its state, and enters the right stage. |
| `forcepower:new-project` | For a project with no code yet: an offer to survey comparable public apps first, rounds of outcome-phrased questions one topic at a time, one coherent stack proposal with "Hard to undo" and running cost flagged, a project vision in `docs/forcepower/project.md` a fresh session can act on, then the first milestone. |
| `forcepower:brainstorm` | Sizes the idea (Tiny, Small, Large), offers to survey a few public apps that already do the same thing, asks only what changes the design, writes a design note, checks it against a fixed list (code claims, open cases, one story, your choices), and has 1 to 4 Opus reviewers check it before you see it, one of them a red team on a Large or risky design. |
| `forcepower:plan` | Turns the design into tested tasks, each tiered Easy, Medium or Hard; about ten is the comfortable size. A specialist answers a question the design cannot, with sources. Claude checks the plan against a fixed list (proofs that fail on broken code, files that exist, nothing left to guess), then 1 to 3 Opus reviewers check it before you see it. Approved by the design when it makes no new choice. |
| `forcepower:implement` | Builds the tasks in order with the evidence each one owes, diagnoses a failure instead of retrying it, keeps scope details current, walks your Acceptance checks, lands the branch once you accept, under the repository's own rules. |
| `forcepower:review` | Two to four independent reviewers per branch, by the plan's hardest task: standard and red team on every plan, plus bug hunt and risk review on Hard, plus Claude Code's `/code-review` on Medium; and a focused check where a later task depends on an uncertain contract. Findings are confirmed and fixed, rejected with evidence, listed for later when minor, or brought to you. |
| `forcepower:project-review` | A whole-project review, only when you ask for one. It starts only from its typed command, `/forcepower:project-review`; asked for in words, Claude gives you that command and starts nothing. Reviewers, each in its own copy of the main branch, score the code against your vision, look for security weaknesses (a security reviewer, on Fable if you say yes), measure how many small planted bugs your tests catch, and read how the work went. A project over about 5,000 lines is split into areas by function, each read in full by its own bug reviewer; the planted-bug test is shared among up to three reviewers, about 20 minutes of test runs each, with no file in two shares, and none runs when test strength cannot be measured. The one-line count before they start names each area. Copies left by another review, running now or stopped, are named first with the commands to remove them, and you choose to go on or wait. One report in `docs/forcepower/reviews/`, whose problems become proposed pieces of work; nothing in the project is changed or fixed. |
| `forcepower:code-quality` | A code-quality check of the whole project or one area, only when you ask for one. It starts only from its typed command, `/forcepower:code-quality`; asked for in words, Claude gives you that command and starts nothing. You see the files in scope with their line counts and choose five or eleven reviewers (five cost about what a whole-project review does, eleven a little over twice that). Each works in its own copy of the main branch and grades its kinds of AI-written mess 1 to 10: complex functions, crowded files, duplicates, leftovers, hidden failures, boundaries, change coupling, hard to follow, more than needed, inconsistency and ease of change. The lead checks, dates and follows the findings into one report in `docs/forcepower/reviews/`, counted against the last report of the same area, whose problems become proposed pieces of work; mess that came through Forcepower is set against the rule that should have stopped it. More than about 5,000 lines a reviewer is split into areas you choose from, the same areas as a whole-project review's report at the same commit. Run it after a whole-project review, which keeps test strength, bugs and security beyond what the reviewers meet. It names copies left by another review first, as the whole-project review does. Nothing in the project is changed or fixed. |
| `forcepower:status` | Where the work stands, when you ask: what waits on you, each plan in flight with its tasks done, parked plans, milestones, Follow-ups and finished work, read from the plan files on this computer. It changes nothing. |

## Harder designs

When a large design shows at least two signs of being hard, such as crossing several parts of the app or breaking new ground, Claude suggests using Fable, a stronger and more expensive model, for the design and the plan, and then building on Opus. You make the switch yourself in the model picker.

## Long pieces of work

Claude works best with a fresh start, so a long plan is built across several sessions. After every four tasks, after a task whose failure had to be diagnosed, after the session's memory has been condensed, or after you have had to correct the same misunderstanding twice, Claude stops and hands over. In the Claude desktop app the build carries on by itself: the session where you approved the plan, or typed `/forcepower continue`, starts each next session until the plan is done, and saying stop there halts it; only a repeated correction waits with a card to click. Anywhere else you get two words to type in a new session, `/forcepower continue`. The plan file remembers everything, so nothing is lost.

## Keeping code in clear parts

Forcepower keeps code split into clear parts, so that the next change, and the next review, stays easy. Each new job the app takes on gets its own place instead of being piled into a file that already does several. When the code a change touches would benefit from a rebuild the change itself does not need, the rebuild is not done: the design records it as a rebuild left for later, and Claude names it when the work lands; you can ask for it as a safe restructure whenever you like. A file past its Check size, below, takes no new separable job, such as a loop or a backfill; those get their own place, and the rebuild it records is offered when the work lands.

A file's size is a reason to look again, never a reason on its own to split it. For a Small or Large change, Claude measures each file the change touches against three sizes for its language:

- **Comfortable**: a new file starts within it, or the design says why not.
- **Check**: the design names the file and the jobs it does, says whether this change adds a job there or only extends one, and names any function in it that has grown too long. From then on that file is guarded like a crowded one, both during the build and in every review.
- **Record**: if the file does two or more jobs, every design that touches it records its rebuild as left for later, so the debt is named each time the work lands instead of growing unnoticed.

The numbers differ by language: for example 300, 500 and 1,000 lines for Python, and 800, 1,000 and 2,000 for Dart. The full table is in `skills/forcepower/sizes.md`. Generated code, data, configuration, migrations and documentation are not counted, and a test file counts half its lines. A tiny change is not measured.

Your project can set its own numbers in the `CLAUDE.md` or `AGENTS.md` at its root. They replace the table for the languages they name, or for every language when they name none. For example, "Dart files: 600, 900 and 1,500 lines" replaces only the Dart row. A single limit such as "keep files under 400 lines" counts as both the Comfortable and the Check size, with Record at twice it.

## Money, people's data and access

When a change touches money, people's data or access, the code that decides (a fare, a discount, who may see a record) takes plain values and returns the answer, so it can be tested on its own. It runs where users cannot change it: on the server or in database policies, never only in the browser. Every permission goes through one shared check, and the project's CLAUDE.md records where both live. When the same calculation is made in two places, Claude asks whether to move them to one, since that can change amounts people already saw or paid. The final review treats a decision anyone can get around as Critical.

## What a project teaches

**What a project teaches is kept.** Forcepower keeps one lessons file per project, `docs/forcepower/lessons.md`, and reads it when a build session starts. A lesson is written when a failure's cause was not the first guess, when you had to correct the same thing twice, or when the same process slip turns up again. It holds at most 20 one-line lessons and is yours to edit or trim. When a long build pauses for a fresh session, and when the work is finished, before the final review, Forcepower reports a process check in one line: whether every finished task has its record and evidence, nothing was left unsaved, and promised reviews ran.

## A slow test suite

**A slow test suite is noticed.** When a planned build is finished, Forcepower records how long its tests took. Once they take over two minutes and twice as long as before, it says so when asking for your yes and offers a test tidy, its own piece of work, started when you ask. No test is changed or removed without its own design and your yes. A tidy first makes the tests faster without changing what they check, such as running them side by side, and only offers to merge or remove tests if they are still slow after that.

## The project's own code checks

**The linter and type checker the project already uses run in every build.** Forcepower finds them in the project's own scripts, documentation and CI set-up, runs each in a form that only reports, and runs them after every task's proof and again with the whole test suite at the end and at landing. A task is not finished while a check fails; a warning the project's settings let pass does not count. A reported problem is fixed, never silenced: the only skip allowed is a false alarm, on its own line with the reason beside it, and the reviewers treat a skip without a reason as a defect. When the project already has errors, the plan's first task clears them without changing what the app does, and you see it before the build starts; saying no sets the plan aside until you pick it up by name. A tiny change leaves the file it changes clean and adds no new error. A project with no linter or type checker runs none, and Forcepower never installs one unasked. A check that cannot run here, or one that would send code to an outside service, is named as not run.

## Follow-ups

**Follow-ups are marked once handled.** Tell `/forcepower` that a Follow-up is done or no longer wanted and it is marked done or dropped in its plan; saying a mark was wrong takes it off. A piece of work whose design note lists the Follow-ups it takes marks them done when you accept it, and the message asking for your yes names them. The status view lists only the open ones.

## Conventions

Design notes live in `docs/forcepower/designs/`, plans in `docs/forcepower/plans/`, project review and code-quality reports in `docs/forcepower/reviews/` (each committed the same way: with the next piece of work or, when it lists security findings on a public repository, only on your yes). The plan file is the ledger and keeps its path and task numbers for life: each task has a `- [ ] done (base: <sha>)` line that gains its proof when ticked (and a `Focused review` line when its contract was checked), and the header carries `Approved`, `Reviewed` (or `Self-checked`, or a Tiny change's `Tiny review`), `Accepted`, `PR`, `Awaiting merge`, `Landed`, `Parked`, `Blocked` and `Abandoned` markers so a fresh session can resume anywhere. Only an independent branch review writes `Reviewed`.

## Where each rule lives

Shared rules live in one place each and load only when a step needs them:

- `skills/forcepower/tiers.md`: Hard signals, the Easy and Medium tiers, and the list of choices that are always the user's.
- `skills/forcepower/structure.md`: code structure (responsibilities, crowded files, homes, separable units, tests as callers, outside names).
- `skills/forcepower/sizes.md`: the size pointers per language for code structure.
- `skills/forcepower/decisions.md`: high-risk decisions and the shared permission check.
- `skills/forcepower/restructure.md`: the safe restructuring path (pin, then move).
- `skills/forcepower/docs.md`: the documentation rule (what CLAUDE.md is for, the documentation task, the review check).
- `skills/forcepower/docs-restructure.md`: tidying a grown documentation file, such as CLAUDE.md.
- `skills/forcepower/git.md`: Git rules.
- `skills/forcepower/checks.md`: the code checks, the project's own linter and type checker (finding them, the Code checks line, what green means, fixed never silenced, where they run).
- `skills/forcepower/checks-clear.md`: clearing old linter and type errors first (the clear task, a new plan, a build already under way, telling the user); read only when old errors are found.
- `skills/forcepower/app-survey.md`: the app survey (when it is offered, its fixed words, what the findings become).
- `agents/researcher.md`: the web-only searcher's own rules.
- `agents/reviewer.md`: the review seat's tools and model; its rules are the briefs.
- `skills/forcepower/models.md`: roles and models.
- `skills/forcepower/fable.md`: when Fable is offered.
- `skills/forcepower/no-reviewer.md`: what happens when no independent reviewer can run.
- `skills/forcepower/marks.md`: marking Follow-ups done or dropped, taking a mark off, and the user's ruling on a review finding; it starts no stage.
- `skills/forcepower/test-time.md`: what happens when a finished build's tests took over 120 seconds, and the test tidy.
- `skills/forcepower/review-rounds.md`: the design and plan review rounds.
- `skills/review/brief.md`: the reviewer's brief (read by the reviewer agent, not the lead).
- `skills/review/focused.md`: focused review.
- `skills/brainstorm/design-note.md`: the design note's questions, format and review.
- `skills/brainstorm/design-brief.md`: the design review round's brief.
- `skills/brainstorm/milestones.md`: milestones and splits.
- `skills/plan/plan-brief.md`: the plan review round's brief.
- `skills/implement/accept.md`: accepting finished work and closing.
- `skills/implement/blocked.md`: the options when a task is blocked.
- `skills/implement/resume.md`: resuming a started task.
- `skills/implement/diagnose.md`: diagnosing a failure.
- `skills/implement/hard-task-check.md`: a Hard task's invariant check.
- `skills/implement/repeated-correction.md`: a repeated correction.
- `skills/implement/no-test-runner.md`: a layer with no test runner.
- `skills/implement/chain.md`: in the app, the driver that starts each next build session by itself until the plan is done.
- `skills/implement/chain-tell.md`: what the driver tells you: one line per finished task, one when the build stops and may need you, and the start of Finish; nothing about hand-overs or reviews.
- `skills/implement/handover.md`: a stop that hands over to a fresh session, with a card to click after a repeated correction, or the two words `/forcepower continue`.
- `skills/implement/lessons.md`: the project's lessons file, `docs/forcepower/lessons.md`: what a lesson is, and what happens when the file is over its size.
- `skills/implement/pause-check.md`: the process check at a session pause and at Finish.
- `skills/implement/landing.md`: landing.
- `skills/implement/recover.md`: landing's rarer paths.
- `skills/implement/tiny.md`: Tiny changes.
- `skills/project-review/brief.md`: the brief for the project review's reviewers (the lead reads only its Test environment and Scores); the code-quality reviewers follow its Hard rules and Test environment too.
- `skills/project-review/security.md`: the project review security reviewer's own rules.
- `skills/project-review/areas.md`: splitting a whole project into areas one reviewer can read in full, for the project review and the code-quality check.
- `skills/project-review/disclosure.md`: whether an uncommitted project review or code-quality report is committed, by whether the repository can be confirmed private.
- `skills/code-quality/brief.md`: the brief for the code-quality reviewers (the lead reads only its Grades).

## The checks

Validation scenarios, the static check and the exercises are kept under `validation/` with the development copy and are not part of the published plugin. The static check also holds each path a session reads under a word limit.

The README is held under a word cap set beside those limits, so it stays short for the people who read it. The cap is not raised by the words a change adds: a later feature goes on this page, or replaces something in the README. Raising the cap is the user's decision, asked in a design note.

## Publishing

Changes are made in the private development copy and published from there: `python tools/publish.py` shows what would be published, and `python tools/publish.py --push` publishes it. Only the paths in `tools/public-files.txt` are published, and the decision whether anything may be published lives in `tools/gate.py`. Pull requests on the public copy are never merged there; a fix is made in the development copy. Releases and tags are never made on GitHub's website, and a tag made there is deleted to clear the next publish.
