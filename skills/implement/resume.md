# Forcepower: Resume

Read by implement's Start when it finds a started task, and after a compaction.

## A started task

A started task is verified before continuing: read `git diff <base>..HEAD` against the task's Delivers line and run its Proof. Delivered and green: run the Hard task check first when the task is Hard and no commit records one, then continue from Each task step 5; when nothing is left to commit, the tick commit in step 7 carries the evidence. Partly delivered, or red: finish it from step 3. A started task whose Note says "redo from step 3" and does not end "done" goes to step 3, whatever its diff and Proof show. Uncommitted changes confined to the task's Files are the interrupted work: finish them.

## After a compaction

After a compaction, re-read the plan header, the current task's packet and `docs/forcepower/lessons.md` when it exists, nothing more. A session that had reached a stop that hands over also reads `skills/implement/handover.md` and follows its The id is lost before anything else. A driver, whose scratchpad holds a `chain-<plan file name>.md` file, follows `skills/implement/chain.md`'s Compacted instead; a build session whose pause found a Chain line keeps Session pause's refusal instead.
