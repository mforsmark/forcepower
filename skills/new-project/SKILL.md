---
name: new-project
description: Use when the user wants to start a new application or project and there is no repository yet, or the repository holds no application code and no docs/forcepower/project.md - before any feature brainstorm.
---

# Forcepower: New project

Turn a project idea into a project vision at `docs/forcepower/project.md` that a fresh session can read and act on without the user explaining anything again, then hand the first milestone to `/forcepower:brainstorm`. The user is not a developer: every question is phrased by outcome, every technical choice is explained in plain language, and anything on the Always the user's list in `skills/forcepower/tiers.md` is theirs to decide. They are not asked to pick technical components one by one.

## Listen first

Let the user describe the project in their own words. Reply with a two-line read-back of what you understood, then start the rounds. For a project whose job public apps already do, the read-back carries the offer in `skills/forcepower/app-survey.md` and no round's questions, the read-back itself asking for no yes; round 1 starts in the next message, a yes runs the survey before it, and the survey's lines open that message.

## Rounds of questions

One topic per message, in this order, each as up to 4 multiple-choice questions with your recommended option first. Skip a topic the user's description already answered and say so in one line. A round ends when its section of the vision can be written without a guess; a point the user cannot answer is written as your recommendation marked "(to confirm)". Ask anything on the Always the user's list in `skills/forcepower/tiers.md` first, over the limit of 4 if needed.

1. **Users and job** - who uses it, what they do today without it (spreadsheets, email, another system), what version one must let them do.
2. **Outcomes** - 3 to 7 things a user can do when version one is done, each checkable by using the app, with its options drawing on the survey's lines when a survey ran.
3. **Data and access** - what it stores, which of that is about people, who may see and do what, how long it is kept, which systems it reads from or writes to.
4. **Constraints** - must-use systems, hosting the organisation allows, where the code will live (a GitHub organisation or account, or this machine only), deadline, budget, languages and locales, who maintains it afterwards.
5. **Stack** - one proposal, as below.

## The stack proposal

Propose one coherent stack in a single message: frontend, backend, database, hosting, authentication, test runner, email or notifications, and payments where money moves, each in one plain-language line with the rough running cost. When a skill in this session describes the organisation's standard application foundation (sign-in, roles, audit trail, secrets, locales), it is the default and the proposal says so. Then ask only about what is consequential: each line flagged **Hard to undo** (changing it later would mean rewriting or migrating: the database, the data model, the hosting region, the authentication provider) and any running cost above a few pounds a month, as outcomes with your recommendation first. Everything else in the proposal is yours to settle, and the user may still change any line.

One unfamiliar area may get a single research agent. Its conclusion goes into the vision with its sources kept as links next to the claim; a price, a free-tier limit or a service restriction is never written down without the page it came from.

## The project vision

Write `docs/forcepower/project.md` with these sections:

- **Goal** - one sentence in the user's words.
- **Users** - who, and what they do today.
- **Other apps** - when an app survey ran, shaped as `skills/forcepower/app-survey.md` says.
- **Outcomes** - the version-one list, numbered.
- **Data** - what is stored, which fields are about people, retention, sources and destinations.
- **Access** - who may see and do what, as roles in plain words.
- **Constraints** - the round-4 answers, one line each.
- **Stack** - one line per component: the choice, the reason, the rough running cost with its source where researched, and "Hard to undo" where it applies. Plus one `Layout:` line naming, by the framework's own convention, where decisions live and, when Access names more than one role, where the shared permission check lives, out of users' reach. Code identifiers, package names and versions live here and under Tools and connectors, nowhere else in the file.
- **Milestones** - numbered, each shippable alone under the rule in `skills/brainstorm/milestones.md` and sized for one plan: one to three Outcomes each, the skeleton counting as one. Milestone 1 is always the skeleton (the chosen stack, the test runner with one passing test, an empty app that deploys to the first environment) plus the riskiest Outcome; its CLAUDE.md names the `Layout:` paths, the command that runs the tests and, when the project has any, the commands that run its code checks.
- **Tools and connectors** - services, connectors or skills that would help this project and how the user connects each, one line each, with the source of any limit or price quoted. Omit if none.
- **Out of scope** - what version one leaves out.
- **Open** - every "(to confirm)" line, repeated so the gate shows them together.

## Done when

Show the user the vision itself, opening with "The parts for you to check: Goal, Outcomes, Data, Access, Milestones, the Hard to undo lines under Stack, and Open". An Open line about money, personal data, access or a Hard to undo choice is asked one final time here, as outcomes with a recommendation, before the yes counts. On the yes: when no repository exists, create it (`git init -b main`, a README holding the Goal); in either case make sure a `.gitignore` suits the stack and ends with `.env`, `.env.*`, `!.env.example` and `**/.claude/settings.local.json`, then block the secrets files as below, and commit what this created or changed on the default branch; clear the "(to confirm)" marks, delete the Open section, and commit `docs/forcepower/project.md` by exact path on the default branch as `skills/forcepower/git.md` describes. When Constraints say the code lives on GitHub, create a private repository there with `gh repo create` under the named account or organisation and push the default branch; otherwise it stays on this machine. Then invoke `/forcepower:brainstorm` for Milestone 1 with `docs/forcepower/project.md, Milestone 1` as its **Builds on**.

**Secrets files.** Before the write, tell the user in one line that Claude Code may ask them to allow a change to the project's settings, and why: it keeps Claude out of the project's `.env` files, which will hold passwords and keys. Then make sure `permissions.deny` in `.claude/settings.json` holds these three rules, in this order: `Read(.env)`, `Read(.env.*)`, `Read(!.env.example)`. An existing file keeps everything it has; when a rule is missing, or the exception stands before either of the others, write all three at the end of the list in that order and remove the earlier exception. Only once the three rules are in the file, make sure CLAUDE.md, created when there is none, holds this line: "Claude cannot open, create or change the secrets files here (`.env` and `.env.*`); make them yourself from `.env.example`, which Claude can open and keeps up to date with every name the app needs." Commit `.gitignore`, `.claude/settings.json` and CLAUDE.md by exact path, together.

**When the write is refused, or the file is not valid JSON,** never pass it over and try no other way to write it: leave the file as it is, write no line in CLAUDE.md, tell the user the secrets files are not blocked, and give them the block below to paste into a later session, with "repair the file first" when it is not valid JSON. The set-up then goes on.

```
Add these three rules, in this order, to `permissions.deny` in `.claude/settings.json`, then add this line to CLAUDE.md:
Read(.env)
Read(.env.*)
Read(!.env.example)
Claude cannot open, create or change the secrets files here (`.env` and `.env.*`); make them yourself from `.env.example`, which Claude can open and keeps up to date with every name the app needs.
```

**Making the file.** Wherever the build needs a secrets file, write `.env.example` with every name the app needs and a placeholder for each, and give the user, in one message, the steps to copy it to `.env` and fill in the values. The lead never asks for a value in the conversation, and a value the user pastes unasked is written nowhere.
