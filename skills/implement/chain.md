# Forcepower: Chain

A driver starts a plan's build sessions.

**Who drives.** With `mcp__ccd_session__start_session` among the tools, deferred included: a session at plan's fresh-session ending, or at a Session pause while the plan has no `**Chain:**` line.

**The scratchpad file** `chain-<plan file name>.md`, never committed, holds `token`, `last started id`, `last started pause sha`, `stop` and `reported tasks`.

**The first start** is made only in a turn the user began. Reaching plan's ending or a Session pause on a turn the app began, end "Say go to start the build; it then runs to the end of the plan." and drive on that go unless the latest commit has since moved. Before the call: the scratchpad file written afresh, with the token, local `YYYY-MM-DDTHH:MM:SS`, `reported tasks` holding every task then ticked, and no stop; `**Chain:** <token>` after the plan's `**Approved:**` line, committed by exact path as `Session chain started`.

**Each start** calls the tool with:

- `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: false`, `wake_when_done: true`, and no `permission_mode`.
- `title` "Build <topic> from Task <N>"; <topic> and `model` as `skills/implement/handover.md` gives them.
- `prompt`: "This session was started on branch `<branch>` at commit `<sha>`. Before anything else, and before loading any skill, run `git rev-parse --abbrev-ref HEAD` and `git rev-parse HEAD`. If either differs, change nothing, check nothing out, say in one line that this start is out of date and that `/forcepower continue` carries on, and stop. If both match, carry on with the next line as if the user had typed it:" then the handover prompt alone on the last line; `<sha>` is the latest commit.
- `background`: at least 80 characters, in the lead's words: the plan path, the branch, and that the plan file holds everything needed; nothing else from the conversation.

Then record the returned id and the pause commit's sha (empty when none).

**On waking** (a started session ended a turn), read the scratchpad file, the Chain line and the latest commit, then tell as `skills/implement/chain-tell.md` says. Start the next session at Task N only when all five hold:

1. the note is about the session recorded as last started;
2. the Chain line holds the token;
3. the latest commit's subject is `Session pause at Task <N>`;
4. the scratchpad file records no stop;
5. the latest commit's sha is not the last started pause sha, so one pause never gets two successors.

Otherwise start nothing; say in one line the first reason that holds, if any:

- "Stopped as you asked." Only when conditions 2, 3 and 5 hold, also remove the Chain line and commit it by exact path.
- "Finish runs in <link>.", at Finish, as `chain-tell.md` says.
- "A repeated correction waits for you in <link>.", when the latest commit's subject starts `Repeated correction:`.
- "The build was taken over in another session, or this session lost its place.", when the token is gone or the scratchpad file is missing.

A refused or failed start is not tried again: remove the Chain line and commit it by exact path, say so, and give the two words.

**Between wakes** the driver changes no repository file but the Chain line, and answers:

- "stop": record the stop in the scratchpad file; reply that the running session finishes its stretch, stop typed there halts it sooner, and `/forcepower continue` resumes.
- "go": re-check conditions 2 to 5 against the latest commit, then start or give the reason, or what `chain-tell.md` gives on go.

**Compacted**, a driver reads its scratchpad file first; handover's The id is lost does not apply.
