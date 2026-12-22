# Forcepower: Blocked

The options offered when a task reaches the Diagnose bound and the plan carries a `**Blocked:**` line.

Offer these with a recommendation:

- **Undo and park:** undo this task to its base and park the plan.
- **A different approach:** try a named different approach.
- **A Fable Specialist:** when the task's core has nothing to copy, or the disproved hypotheses lay in different parts of the system, one Fable Specialist on the failure (`skills/forcepower/models.md`), proposed as `skills/forcepower/fable.md` says, given the task packet, the reproduction from the scratchpad and the three hypotheses with the checks that disproved them, and returning a hypothesis with the check that would confirm it, which the lead then runs as step 3 of `skills/implement/diagnose.md`.
- **Abandon:** add `**Abandoned:** <date>` to the plan on the feature branch, commit, push the branch when a remote exists, close any open PR or merge request as `skills/implement/recover.md` says, and keep the branch; the router treats it as closed wherever it finds it.
- **Ship with a Follow-up:** when nothing Critical is open and the task is neither an `Integrate with` task nor a Move task (`skills/forcepower/restructure.md`), ship with it listed under Follow-ups. A Blocked line saying a check fails only sometimes offers this for an `Integrate with` task too, while nothing Critical is open, and on a restructure's Pin or Move task (a design note with an `**Acts on:**` line) as **Undo and ship**: undo that task to its base, list it under Follow-ups, and ship the ticked tasks, which `skills/forcepower/restructure.md` makes safe to ship, so the move whose own check flaked never ships. Either way the check is listed as `- Known failure: <test> (fails only sometimes)`, which later runs count with the Baseline, so it blocks nothing again.

A Blocked line naming resume (`skills/forcepower/restructure.md`) offers instead: park the restructure again until a further fix lands (recommended when the named pin stayed green); resume with the bug pinned as it is, listing it as `- Pin found:` and appending "done" to the Note; a named different approach or a Fable Specialist, as above, when the bound came from the suite run; or abandon.

Remove the Blocked line when work resumes.
