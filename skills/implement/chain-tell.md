# Forcepower: Chain tell

What a driver says, read by `skills/implement/chain.md` on each wake and on go. Nothing else is said about a started session, a hand-over or a review.

**The waiting line** is "Waiting for my own checks.": a build session the driver started opens a turn's last message, and its recap when it writes one, with it when it ends that turn only to wait for its own agents or background commands, at Finish too.

**At Finish** means the plan has no `**Chain:**` line and a commit after its latest `Session chain started` commit has the subject `Finish started`.

**On each wake**, before the five conditions are judged, and only when condition 1 holds and either condition 2 holds, the build is at Finish, or the latest commit's subject starts `Repeated correction:`, so a driver that lost its place tells nothing:

1. **Task lines.** For each ticked task not in the scratchpad file's `reported tasks`, in task order, one line `Task <N> done: <the task's heading after "Task N: ">`; then add those numbers to `reported tasks`.
2. **The stop line.** The app's wake note quotes the started session's latest report, its recap first, then its final message. When that quote does not open with the waiting line, the latest commit is not a pause commit other than the last started pause sha, and its subject does not start `Repeated correction:`, say "The build stopped at Task <N> and may need you: <link>.", N being the first unticked task, or "The build stopped at Finish and may need you: <link>." when every task is ticked.
3. **Finish.** At the first wake at Finish where `reported tasks` does not hold `Finish`, "Finish runs in <link>." is said, unless the stop line was said at that wake; `Finish` is then added. At Finish the Finish reason holds at every wake and on go, every task ticked or not, and ends `chain.md`'s reason list, so the taken-over reason is never said there; after its first telling it is not said at a wake.
4. A wake with nothing to tell ends with no text.

**No `reported tasks`.** A scratchpad file without the field, as one from 3.21.0, gets it at that wake with every task then ticked, and tells none of them.

**On go**, which is not a wake, the first reason of `chain.md` that holds is said, the Finish reason included; when the re-check starts nothing and no reason holds: "Task <N> is in <link>.", N being the first unticked task and the link the last started session.
