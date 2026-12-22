# Forcepower: No independent reviewer

What happens when a review seat cannot run, after the model chain in the Fallback of `skills/forcepower/models.md`.

## Final and focused reviews

A reviewer that returns nothing, or a report with no verdict, is dispatched once more. In a final review, a seat that fails again hands its lens and findings, before anything is assessed, to a seat that ran, which is asked to review that lens in full; the summary says which lens moved to which seat. A seat that fails twice at its re-check hands its open findings to a seat that ran, which re-checks them; the summary says so. Only when every seat has failed does the lead review in one fresh read of the package and record it as `no independent reviewer`, never on the Reviewed line. For a final review, write `**Self-checked:** no independent reviewer, code <sha>, contract <sha>, base <sha>` (the three as implement's Finish step 2 defines them) instead, leave any Reviewed line as it was, and commit; for a focused review, the Done when in `skills/review/focused.md` gives the line. A plan whose Self-checked line, or Tiny review line, says no independent reviewer is **self-checked**, and only such a plan. Tell the user then; the record keeps saying so, and Walk and ask in `skills/implement/accept.md` says "No independent review ran: the reviewer was unavailable", with one more attempt offered as an option. A self-check is never presented as independent.

Only when the reviewer no longer exists at its re-check is a fresh seat dispatched, with the package regenerated from the first BASE.

## Design and plan reviews

Design and plan review seats follow the same chain from Opus. A seat that no longer exists gets a fresh dispatch with the current document and the same findings. A seat, or a re-check, that returns nothing or a report with no verdict is dispatched once more. A seat that fails again hands its lens and open findings to a seat that ran, as a dropped seat does, and that seat gets a re-check asking the inherited lens now, even when the round would otherwise end the review; that re-check does not count toward the two re-checks in `skills/forcepower/review-rounds.md`, but its record's R counts it. Only when every seat has failed does the lead re-read the document once against every lens its seats held and tell the user that no independent design review (or plan review) ran. It is never presented as independent.
