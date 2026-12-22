# Forcepower: Documentation

The one home of the documentation rule: what a project's CLAUDE.md is for, where the long-form detail goes, how a plan documents a change and how a review checks it. Read when a stage writes or checks documentation; never on the Tiny path.

## What CLAUDE.md is for

CLAUDE.md loads in every session before the first message. It holds what a fresh session would otherwise get wrong: a command, a path, a flag, an environment quirk, a rule of the form "never do X", and a pointer to where the detail lives. It does not hold design detail, how a feature came to be, test counts, measured figures, or "before this, X" chains; those go to the long-form documents or stay in git history. The **removal test** for any line: would removing this line cause Claude to make a mistake? A line that fails it does not belong in CLAUDE.md.

## The project's own rule

When a stage needs the documentation folder or the limit, look in the CLAUDE.md and AGENTS.md at the repository root for two kinds of line: one naming a folder where design or architecture documentation lives, and one giving CLAUDE.md a line or size limit. A line that tells sessions to write documentation into CLAUDE.md itself names no folder and is not a rule. Without a folder line, long-form documents go to `docs/<area>.md`, where `<area>` is the component or feature the design names, the same word the design note's file name uses. Without a limit line, CLAUDE.md is over its limit when it is over 200 lines, counting the files it imports with `@`. This count is separate from the code counts in `skills/forcepower/sizes.md`, which leave documentation out.

## Measuring and recording

Every Small or Large design measures CLAUDE.md, whether or not the change touches it. How it works gives it its own line directly under the `Sizes:` line:

`Documentation: <count> lines (<root file>, plus <N> imported), limit <L> (<source>), folder <path> (<source>)`

where each source is the project's CLAUDE.md, AGENTS.md or "default". When the project's CLAUDE.md asks for something the removal test forbids, such as documenting every feature there, the line ends ", the project's line asking for documentation in CLAUDE.md is not a rule", and the design read-back tells the user so in one line. A repository with no CLAUDE.md writes `Documentation: none`.

Over the limit, Out of scope gets `Restructure: CLAUDE.md - <the kinds of content found: narrative, history, counts, essays>`, except in a restructure note whose `**Acts on:**` line names the file. The feature's own plan never tidies the file.

## The documentation task

A plan has a documentation task when the design gives a fresh session something it must know (a command, a path, a flag, an environment variable, a "never do X") or long-form detail worth keeping (a design point, a procedure). Otherwise it has none. Never more than one, and CLAUDE.md appears on no other task's Files line. A documentation restructure has no documentation task: its Pin, Move and Delete tasks carry the file, as `skills/forcepower/docs-restructure.md` says.

- **Files**: the long-form document first, CLAUDE.md second. A new document gets one index line in the folder's README when the folder has one.
- **Delivers**: what the long-form document gains, and every line CLAUDE.md gains quoted in full: an index line pointing at the document, a Gotcha, a command block, an env-table row. Each quoted line passes the removal test.
- **Proof**: the project's docs tests when it has them, and always the **CLAUDE.md check**: `git diff <base> -- CLAUDE.md` read against the Delivers quotes shows only those lines, and `wc -l CLAUDE.md` gives the summary line, CLAUDE.md's line count after the change. It is a static check, used as implement's Each task step 3 uses a wording check, and the tick and the step 8 line carry the count. A diff that shows more is red: the extra text moves to the long-form document and the check runs again.
- **Claims about CI, deploy or infrastructure** that the task moves or rewrites are checked against the repository's workflow and infrastructure files in the same task, because moved text carries stale claims with it; a claim those files do not confirm is reworded to say what they show.
- **What no task writes**: a test count, a measured figure or a history chain, into any documentation file. **What a docs test may pin**: a behavioural sentence in the long-form document, or a command block or env-table row in CLAUDE.md; never a design sentence, a count or a figure in CLAUDE.md.

## The review check

The final review of every plan whose design note has a `Documentation:` line asks, whether or not the plan has a documentation task (with none, CLAUDE.md gains no line at all); a plan whose note has no such line was written before this rule and is reviewed without it: "CLAUDE.md gained only the lines the documentation task's Delivers quotes; new design prose is in the long-form document; no new test reads CLAUDE.md for a design sentence, a count or a figure; no count or measured figure was written into any documentation file." In a documentation restructure, the rewordings its Delete task lists count as quoted lines. A violation is Important, never Minor.
