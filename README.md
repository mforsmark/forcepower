# Forcepower

Forcepower takes an idea all the way to working, shipped code in Claude Code. It is written for people who build internal business apps without being developers. You never have to read code: every question you get is about what the app should do, with a recommendation.

## How a piece of work goes

Each piece of work has four stages:

1. **Design.** Claude asks only the questions whose answers change what gets built, and writes a short design note that you approve. Reviewers check it before you see it. When other public apps already offer what is being designed, Claude offers to look at how a few do it first. For a large design that looks hard, it suggests a stronger model.
2. **Plan.** Claude turns the design into small tasks, each with the check that proves it works. Reviewers check the plan before you see it; when it raises nothing new, your approval of the design covers it.
3. **Build.** Claude builds one task at a time, writing the test first for logic and fixes, and commits each task with its evidence. A failing test is investigated, never just retried. Code is kept in clear parts, and decisions about money, people's data and access run where users cannot change them.
4. **Review and hand-over.** Independent reviewers, among them a red team that tries to break it, check the finished work. A fix that touches anything on your list below comes to you first. Claude shows you what was built and tells you whether merging it will reach your users; once you accept, it merges or opens a pull request.

A **tiny change** (one file, an obvious fix) skips the design note and the plan; if it touches anything risky, it waits for your approval and gets one independent check. A **brand-new project** starts with a short project vision, which you approve, and is then built one milestone at a time.

A long plan is built across several sessions. In the Claude desktop app each starts by itself, with a card to click only after a repeated correction; anywhere else, type two words in a new session, `/forcepower continue`.

**Code in clear parts.** Each file gets one job (a screen, a data store, a set of rules), so files stay small and easy to change. Line counts only prompt a look, never a split.

## What is yours to decide

Claude makes the technical choices that are easy to change later and writes them down in the design note. Some choices, and the review fixes that would change them, are always yours. Claude brings each one to you as a plain choice with its recommendation:

- anything that changes what someone pays;
- what personal data is collected, kept, shown, exported or logged;
- who can see or do what;
- what people are told or must agree to;
- how a change rolls out to users;
- anything costly or hard to undo;
- anything that goes against a decision you have already made.

## The skills

| Skill | What it does |
|---|---|
| `/forcepower` | Start here. Finds the plan you mean and enters the right stage. Tell it a Follow-up is handled and it is marked done or dropped. |
| `forcepower:new-project` | For a project with no code yet: a project vision, then the first milestone. |
| `forcepower:brainstorm` | Sizes the idea and writes the design note. |
| `forcepower:plan` | Turns the design into tested tasks. |
| `forcepower:implement` | Builds the tasks and lands the work once you accept. Keeps the lessons a project teaches, and notices when the tests get slow. |
| `forcepower:review` | The independent review of a finished branch. |
| `forcepower:project-review` | A whole-project review, only when you ask. It changes nothing in the project but adding its report; one listing security findings on a public repository is committed only on your yes. |
| `forcepower:code-quality` | A check of the whole project or one area for the mess AI-written code builds up, only when you ask. It grades mess, such as copies and leftovers, 1 to 10. Run it after a whole-project review, which keeps test strength, bugs and security. |
| `forcepower:status` | Where the work stands and what waits on you. It changes nothing. |

## Install

```bash
claude plugin marketplace add mforsmark/forcepower
claude plugin install forcepower@forcepower
```

Then start a feature, or a whole new project, with `/forcepower <what you want>`.

If you also run the superpowers plugin, tell Claude in your `~/.claude/CLAUDE.md` that while a Forcepower stage is running, Forcepower replaces these superpowers skills: brainstorming, writing-plans, executing-plans, subagent-driven-development, test-driven-development, systematic-debugging, verification-before-completion, requesting-code-review, receiving-code-review, finishing-a-development-branch and using-git-worktrees. Otherwise both load for the same step and compete.

## Update

```bash
claude plugin marketplace update forcepower
claude plugin update forcepower@forcepower
```

## Where it is written down

Design notes, plans, project review and code-quality reports live under `docs/forcepower/` in your repository. How Forcepower is put together, rule by rule, is on the [reference page](docs/reference.md).

Changes are made in a private development copy and published from there. Issues are welcome.
