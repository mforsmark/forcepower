---
name: brainstorm
description: Use when the user wants to build, add, or change something and the design is not yet agreed - before writing a plan or code.
---

# Forcepower: Brainstorm

Turn an idea into an agreed design, at the size the idea deserves. A clear request already authorises ordinary, reversible work; ask only when an answer changes the design and is not already settled by the request, the repo or an earlier note.

## Size it first

A project with no repository, or with no application code and no `docs/forcepower/project.md`, is `/forcepower:new-project`'s job, not this skill's. A milestone handed over by that skill or by the router is Large; skip the table. For a milestone, a Large note that holds outcomes that can ship alone, or split mode, read `skills/brainstorm/milestones.md` first. For a restructure (the user asks for one, naming a file or not, or asks to act on a `Restructure:` line), or a milestone whose Builds on note has an `**Acts on:**` line, read `skills/forcepower/restructure.md` first; that milestone's note writes the `continues` form. A test tidy, a change made to speed up, merge or remove tests, is never Tiny; read `skills/forcepower/test-time.md` first. Survey the relevant code with an Explorer (`skills/forcepower/models.md`) when it is more than a handful of files, and keep its conclusion. Several independent subsystems in one request: propose the split and its order first; the first piece is sized below, the rest go in its Out of scope.

A Large change or a project milestone is checked against the Architect signals in `skills/forcepower/fable.md` before the first question, as that file says. For a Small or Large change that gives the people who use the app something other public apps also offer, or that names another app or asks what others do, read `skills/forcepower/app-survey.md` and make its offer as its own message before Questions, after the Fable proposal is answered when one was made; a yes runs the survey first.

| Size | Signal | What you produce |
|---|---|---|
| Tiny | One production file (its test may change too), obvious change, no behaviour fork | Two sentences: what you will do, and whether a Hard signal from `skills/forcepower/tiers.md` applies. Then `/forcepower:implement` in Tiny mode, as Done when says: no note, no planning stage, risk checks as for any task of that Tier. |
| Small | A few files, one clear approach | Design note of half a page, then `/forcepower:plan`. |
| Large | Several components or a real architectural fork | Design note, usually no more than three pages, with the fork decided, then `/forcepower:plan`. A note that cannot be delivered as one plan is two milestones. |

## Done when

Tiny: the two sentences are the read-back. With no Hard signal, end with "Starting now; say stop to change anything" and invoke `/forcepower:implement` in Tiny mode without waiting. With a Hard signal, ask for a yes first and invoke it on the yes.

Small and Large: read `skills/brainstorm/design-note.md` and follow it, from its Questions to its Done when.
