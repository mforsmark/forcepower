# Forcepower: The design note

Read by brainstorm for a Small or Large change, once Size it first has set the size.

## Questions

Batch them in one message, up to 4, as multiple choice with your recommended option first. The user is not a developer: phrase choices by outcome. Place anything on the Always the user's list in `skills/forcepower/tiers.md` first in the batch, over the limit of 4 if needed, except a rollout choice the batch has no room for: record it as your recommendation in Decisions marked "(to confirm)", so they rule on it at the gate. Everything else that is reversible and inside the request, decide yourself and record it in Decisions.

## Approaches

Where a genuine fork exists, give your recommendation and the one alternative worth considering, with the reason in two sentences; otherwise state the approach and move on.

## The design note

Write `docs/forcepower/designs/YYYY-MM-DD-<topic>.md`. Under Goal, one line `**Forcepower:** <version>`, the version in the `.claude-plugin/plugin.json` beside this plugin's skills folder. Always these sections:

- **Goal** - one sentence, in the user's words.
- **Decisions** - each choice made above, one line each, with the chosen value; later stages append to it.
- **Constraints** - hard rules the work must respect: what must keep working as today, data that must not change, versions, environments, earlier-milestone contracts. Omit the section if there are none.

  Decisions and Constraints are written in product terms; a field, type, function or file name belongs in How it works.
- **How it works** - the shape of the change: which components, what flows between them, and the names (fields, types, functions, files) the plan will need. Prose, not code. For a Small or Large change, once the approach is chosen, survey each existing file it will change for its size and responsibilities as `skills/forcepower/structure.md` defines them (reuse the Explorer's survey when it covered them; for more than a handful of files, an Explorer with the absolute path of `skills/forcepower/structure.md` in its prompt). How it works then names where each new responsibility lives and each crowded file the change touches with its responsibilities, says why when a new responsibility still goes into a crowded file, and puts a rebuild the change does not need in Out of scope as a `Restructure:` line, and writes the `Guards:` line in How it works when the Internals rule asks for one; these module boundaries are yours to set, never a question for the user.
- **Out of scope** - what this deliberately leaves out, including later milestones or pieces of a split.
- **Acceptance** - 3 to 7 checks the user can verify by using the thing. A check that cannot be exercised by hand (an alarm fires, a switch prevents a call) says what proves it instead, so the plan gives it a test.

A note of any size adds one of these sections when the plan would otherwise have to guess at it; a note whose change reads, stores or shows anything about an identifiable person always has Privacy and security. Every line in these sections is an obligation the plan must map to a task:

- **Builds on** - the earlier milestone's note and plan paths, and `docs/forcepower/project.md, Milestone N` for a project milestone.
- **Data** - new or changed tables and fields, and how existing rows migrate.
- **Failure modes** - what goes wrong, what the user sees, what happens to their data.
- **Rollout** - feature switches, which environment turns it on first, how to turn it off.
- **Privacy and security** - personal data handled, who may see what, what is logged, how long it is kept.
- **Follow-ups taken** - each Follow-up this change delivers, one line each, as its plan path and the line's opening words, quoted; acceptance marks them done. A Tiny change takes none.

## Check before review

Before the review is dispatched, work through these four steps and fix the note at each:

1. **Code claims.** Open every existing file, function, field, type and behaviour How it works relies on. Correct the note where the code differs, and write anything not found as new.
2. **Open cases.** For each rule in Decisions and How it works, name what happens when its input is empty, missing, repeated, stopped halfway or arrives twice at once. A case that can occur gets its outcome in How it works or a line in Out of scope; it adds no Decision or Acceptance check, and an outcome that is the user's choice goes to step 4.
3. **One story.** Every Decision appears in How it works, every Decision that changes behaviour has an Acceptance check or says what proves it, and two sections describing the same rule say the same thing.
4. **The user's choices.** Every Decision on the Always the user's list in `skills/forcepower/tiers.md` carries the user's answer. One that does not is asked now, as Questions says, and its answer recorded; only the rollout choice Questions allows may stay "(to confirm)".

## Design review

Once the note is written and checked, and before Done when shows it, follow `skills/forcepower/review-rounds.md` with the brief `skills/brainstorm/design-brief.md`, whose absolute path is this skill's base directory (shown when the skill loaded) plus `design-brief.md`. The three lenses, in order, are "Will the plan have to guess?", "Does it fit the code?" and "What can go wrong for people?"; the red-team seat, when `review-rounds.md` adds one, asks the brief's Red team row. The size is the one set in brainstorm's Size it first; the signals are the Hard signals the note meets and the Architect signals checked there. When the review ends, append `Design review: ` and the record line to the note's Decisions.

## Done when

Run Design review first, then show the user the note itself. The read-back opens with "What the review changed", as `skills/forcepower/review-rounds.md` says. Then "The parts for you to check: Goal, Decisions, Acceptance, and Privacy and Rollout if present; How it works is for the plan stage". Before showing it, move any code identifier left in Decisions or Constraints to How it works. Then ask for a yes, with the review's questions for the user first, each with its recommendation; record each answer in Decisions. On the yes, remove any "(to confirm)" marks, create the feature branch as `skills/forcepower/git.md` describes and add its **Branch** line to the note (in split mode both exist: stay on the branch and keep the line), commit the note there with its exact path, then invoke `/forcepower:plan`.
