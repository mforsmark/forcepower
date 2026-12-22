# Forcepower: Accept and close

Asking for the user's yes on finished work, and closing once it is given.

## Walk and ask

Read Policy in `skills/implement/landing.md` for who may merge, then walk the design note's Acceptance list yourself where you can (a record without a note: its Goal line and each added task's Delivers line):

- Check the app's configuration points at a development or test environment first.
- Ask before any step that sends a message, charges money, or changes stored data.
- Start it the way the plan's Run line says; if that line says "ask", ask once in product terms how they normally start it and record the answer there.
- For a task that calls an external service, make one real call in a development account if credentials for one exist, and compare the shape of the response with the recorded fixture; when no credentials exist, say so.
- Report in product terms, never with a shell command (start the app for them, or describe starting it their usual way): what shipped, where to click to see each Acceptance check, whether a server was left running. Then ask for the yes in two lines: what the yes does ("I will merge this into main now", "I will open the pull request and merge it", or "I will open the pull request for <who> to merge") and whether that reaches users, checked against the repo's deploy configuration and the design note's Rollout section when there is one; when the plan is self-checked, the line `skills/forcepower/no-reviewer.md` gives; then "Not checked: <each Acceptance check you could not exercise, each external call you could not make and each code check listed as not run, by name, or 'nothing'>". When the design note has a Follow-ups taken section, the same message names each Follow-up the yes will mark done, by its plan and opening words, and each taken line it will not mark, with why. Name every `- Known failure: <test or summary line> (Baseline)` Follow-up in the same message, with any mark at its end, as a test that was already failing before this work began, and every `- Process check open:` Follow-up, also with any mark at its end, as a process slip still open. When the plan's `**Test time:**` line ends `tidy proposed`, the same message carries the proposal as `skills/forcepower/test-time.md` says. Unchecked items also go under Follow-ups as open.

## Changes asked for

Each change the user asks for becomes an extra task with a tier, run through implement's Each task, then back to Finish step 1. A change to the Acceptance list itself changes the contract sha, so the review is refreshed for the checks it touched.

## On the yes

Add `**Accepted:** <date>, Claude merges` to the plan on the feature branch when the yes said Claude would merge, else `**Accepted:** <date>, a maintainer merges`; the line records a role, never a name. When the design note has a Follow-ups taken section, first mark those lines as Automatic marks at acceptance in `skills/forcepower/marks.md` says, in the Accepted line's commit. Commit, then load `skills/implement/landing.md` and follow its Land section. The yes authorises exactly what Walk and ask described; if landing turns out to do something materially different (it reaches users when you said it would not, it needs a merge you said you could make), stop and ask again; when the new yes changes who merges, rewrite the Accepted line's merger to match and commit before going on. A later session resuming an interrupted landing starts after the Accepted line: its merger stands for the yes. An Accepted line naming no merger is left for a maintainer to merge.

**Closing message.** Finish with one line telling the user where the change is (in the default branch, or awaiting merge by whom), repeating whether that reaches users and, when the plan is self-checked, that no independent review ran, that the open Follow-ups sit at the end of the plan, each `Restructure:` line in the design note's Out of scope as a rebuild left for later that is offered as the next piece of work once this change has landed. When the Goal line ends "then resume the parked restructure <plan path>", or a Follow-up starts `- Pin found:`, the message also carries what the Closing message bullet in `skills/forcepower/restructure.md` says; when that Out of scope names a next milestone, what Closing message in `skills/brainstorm/milestones.md` says. When the design note has a Follow-ups taken section, each line of it that does not end marked done by this plan is named as not marked, so a resumed landing names them too. A `- Test tidy agreed` Follow-up is named last, as work that starts only when the user asks `/forcepower` for a test tidy.

## Rollout offer

If the design note's Rollout section names a first environment, offer to turn the switch on there now and walk the Acceptance checks against that environment, with the same asks as Walk and ask.
