# Forcepower: Review rounds

This is the one place for the rules both document reviews share; each review's lenses, evidence rule and report format live in the brief the loading skill names (`skills/brainstorm/design-brief.md` for the design review, `skills/plan/plan-brief.md` for the plan review). A document review never writes or stands in for a Reviewed, Self-checked, Focused review or Tiny review line.

## Seats

A Small change gets 1 seat, a Large change or a project milestone 2. Add 1, once, when the work meets a Hard signal in `skills/forcepower/tiers.md` (for a plan: when any task's Tier is Hard), or when two or more Architect signals in `skills/forcepower/fable.md` hold. Never more than 3. A Tiny change has neither review. A plan takes the size and any Architect signals from its design note's latest Design review record (or its "Designed on Fable" line).

The brief lists three ordinary lenses. 1 seat asks all three; 2 seats split them as lenses 1 and 2, then lens 3; 3 seats take one each.

A design review adds a red-team seat when the change is Large, a project milestone, or meets a Hard signal, and not otherwise. A plan review never adds one. The red-team seat comes on top of the count above and of "Never more than 3". It is dispatched with the design brief's Red team row alone, and no other seat is dispatched with that row. After dispatch it is a seat like any other: it can inherit an ordinary lens, and its own lens can pass to an ordinary seat. The seat count in the one line to the user includes it, and that line says a red team is among the seats.

## Dispatch

Tell the user in one line that the review is starting and with how many seats; say nothing more until the read-back. All seats go out in one message as Reviewers, as `skills/forcepower/models.md` says, without a worktree. Each prompt carries paths and per-run lines only, with no summary or defence of the document: the brief's absolute path, the seat's lens or lenses by their exact wording, the document path, the tiers path, the path of `skills/forcepower/structure.md`, the path of `skills/forcepower/docs.md`, the path of `skills/forcepower/decisions.md`, the path of `skills/forcepower/restructure.md` when the design note has an `**Acts on:**` line, every Builds on path, the Explorer's conclusion if one ran, and for a plan seat the design note path. The request a finding may cite is the design note's Goal line.

## Assess

Each finding gets one outcome, judged against the document and the repo:

- **Fixed**: the lead edits the document.
- **Rejected**: with a stated reason: the request or a repo line that contradicts the finding, or, for a Minor finding, that the plan can fill the gap without guessing.
- **For the user**: a fix that touches anything on the Always the user's list in `skills/forcepower/tiers.md`; for a plan, also any fix that would change the design note's Decisions. Each becomes a question for the user. A Critical finding is never rejected because it conflicts with an agreed Decision; that conflict is for the user.

The same finding from two seats gets one outcome, and each seat that raised it gets that outcome at its re-check.

A fix for a Minor finding rewords or removes; it never adds a Decision, an Acceptance check, an obligation line or a task. A Minor finding that would need one is raised to Important, naming the guess the plan would otherwise make, or rejected. A Minor finding that a design note lacks its `**Forcepower:**` line is always fixed, with the version the plugin runs now.

## Rounds

A round with any Critical or Important finding that was fixed or rejected is followed by another. A round with only Minor findings, none, or serious findings all marked for the user ends the review.

The next round has exactly this many seats: the previous round's count when any finding was Critical, otherwise that count minus one, never below one. Seats are kept in this order up to that number: those with a Critical finding, then an Important one, then the most findings, then the rest. A dropped seat's open findings and lens go to a kept seat, which takes on that lens as well.

Each kept seat gets a re-check by agent name, as `skills/forcepower/models.md` says, all in parallel. The re-check carries the seat's own findings plus any it inherits, each with its outcome and, for a rejection, the reason, and names any lens it inherits. It asks two things: is each finding resolved, and did the edited document gain a new Critical or Important finding within the seat's lenses? Nothing is assessed or shown to the user until every kept seat has replied. A rejected finding the reviewer still holds becomes a question for the user.

The review stops after a round with no Critical or Important finding left to check, or after the second re-check. After the second re-check, every Critical or Important finding from that round that the lead did not fix, a rejected one included, becomes a question for the user with a recommendation, and any fix made after it is listed to the user as not re-checked.

## Read-back

The stage's read-back opens with "What the review changed": one line per fix in product terms, any fix marked not re-checked, and, when no independent reviewer ran, that no independent design review (or plan review) ran.

## Record

One line, in the place each skill names: `<date>, <N> <model> (<size>, <signals that held>), <R> rounds: <a> fixed, <b> rejected, <c> for you`. N is the first round's seat count and model the one the seats ran on, or each model with its count when they differ (`2 Opus + 1 Sonnet`). N counts the red-team seat. The parentheses list every Hard and Architect signal that held, not only the one that added a seat, so a plan can read them; with none, the size alone. R counts the first round and every re-check. When every seat failed, `no independent reviewer` replaces `<N> <model>`.

## No reviewer

A seat or re-check that returns nothing or no verdict, or a seat that no longer exists: `skills/forcepower/no-reviewer.md`.
