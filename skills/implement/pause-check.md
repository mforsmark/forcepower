# Forcepower: Process check

Read at a Session pause, after the pause's Note commit and before its message, and at Finish, before step 1's Test suite. Each check is a command over the plan and the commits, never the lead's judgement of its own work. The check rewrites no commit and never discards or sets aside uncommitted work.

Run all four over every task whose checkbox line starts `- [x] done`:

1. **Record.** The tick has the full form of Each task step 7, `- [x] done (base: <sha>) proof: <command> <summary> @ <code sha>`, and `git merge-base --is-ancestor <sha> HEAD` succeeds for both shas.
2. **Evidence.** Skipped for a task Record found. Among the messages of `git log --format=%B <base>..HEAD` that name `Task N` as a whole number (Task 1 is not Task 10), one holds the first word after `proof: ` on the tick, the command's name or the kind of check, matched without regard to case and without a backtick; nothing more of the tick is parsed. A `Note: process check` line under the task that names record or evidence and ends "repaired" stands in for such a message.
3. **Unsaved.** `git status --porcelain --untracked-files=no` prints nothing, and no path on a ticked task's Files line, nor `docs/forcepower/lessons.md`, is untracked.
4. **Reviews.** Every ticked task with a `**Review before dependants:**` line has a `Focused review:` line under it.

## Repairs

1. **Record.** Run the task's Proof once, as Each task step 4 runs it. Green: rewrite the tick in the full form at the current code sha and commit. Red: edit the line back to `- [ ] done (base: <sha>)` and commit; it is a started task again, which `skills/implement/resume.md` verifies and finishes. A tick with no base, or a base that is not on the branch, is left ticked. A Proof that is not a command to run, a visual or manual check, is not run again: the finding stays as found.
2. **Evidence.** Run the Proof once, with the same exception. Green: the Note below carries the command and its summary line. Red: as Record's red.
3. **Unsaved.** A plan, design note or lessons file whose `git diff HEAD --numstat -- <path>` shows 0 deleted lines, staged changes included, and a lessons file not yet tracked, is committed by exact path. A diff that deletes or rewrites a line may be the user's own edit: it, and every other uncommitted or untracked file, is left untouched.
4. **Reviews.** Edit the line back to `- [ ] done (base: <sha>)` and commit; the next session's resume continues from step 5 and so runs step 6.

## Record and tell

Write each finding as `Note: process check <date>: <record | evidence | unsaved | reviews>, <what was found>, <repaired | open>` under the task it concerns, or as a `- Note:` line under Follow-ups when it concerns no task, and commit the plan by exact path. The outcome is `repaired` only for a completed tick, an evidence Note with a green summary line, a committed file, or a Note closed as below; a task turned back to started, and anything left untouched, is `open`. A finding the plan already holds an open Note for is not written twice. An open Note that names record, evidence or reviews is rewritten to end `repaired`, and the plan committed, when, once this run's repairs are done, its task is ticked and the run leaves no finding of those three open on it.

**A recurring slip** is a new finding of the record, evidence or reviews check when the plan already held a `Note: process check` line of that check name before this check began. It writes a lesson with the source word `process`, as `skills/implement/lessons.md` says. Not recurring: two tasks with the same slip in one run of the check; a finding still open from an earlier run; any finding of the unsaved check.

The pause message gains one line between the step 8 line and the pause sentence: `Process check: nothing found.` or `Process check: <n> found, <m> repaired; still open: <each in plain words>.` A lesson written here follows it, and so does the drop proposal of `skills/implement/lessons.md` when `docs/forcepower/lessons.md` holds more than 20 lesson lines. When a repair turned a task back to started, the handover prompt names that task, the first unticked one.

## At Finish

The four checks and their repairs run as above, with these differences:

1. **Finished now.** A task a repair turned back to started is finished at once, as `skills/implement/resume.md` says for a started task, and Finish then starts again at step 1, which runs this check again.
2. **Turned back once.** A ticked task with an open `Note: process check` line of that check name under it, written at a pause or by an earlier Finish check, is not turned back again. For a Record or Evidence finding the Proof is still run once at each start of Finish: green is repaired as above, and a Note ending `repaired` is written for it; red leaves the task ticked and the finding open, with no second Note. A Reviews finding on such a task stays open, with no second Note.
3. **Told.** Say the `Process check:` line as each check ends, before a task is finished or the suite runs; a lesson written here follows it, and so does the drop proposal. No handover prompt is written. A Session pause that falls due while a turned-back task is still unticked is an ordinary pause, and its handover prompt names the first unticked task.
4. **Kept.** Each finding still open when the check ends, on a ticked task or on no task, has one line under Follow-ups, `- Process check open: <the finding in plain words>`: when the line is missing it is written (one with a mark at its end counts as present, so it is not written twice), in the commit that holds the finding's Note, or in a commit of its own when no new Note is written. A Finish check that repairs the finding, or no longer finds it, removes that line and commits the plan by exact path. Unsaved work that is not the plan, the design note or the lessons file is left untouched and named, as at a pause.
