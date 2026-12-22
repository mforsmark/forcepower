# Forcepower: Project review brief

Read by the project review seats and the code-quality seats; the lead reads only its Test environment and Scores, for Assess. Your prompt names this file by absolute path with what differs per run: your seat, the reviewed sha, the vision paths, a file holding the timing lines, and the count (or, for the timing run, the test commands), any area or part file, and the paths of the tiers, structure, sizes and docs files, and the decisions file. The security seat's prompt also names `skills/project-review/security.md`. Everything else a seat needs is here.

## Hard rules

- Before anything else, run `git branch --show-current` in your worktree. When it does not print a branch starting `worktree-agent-`, stop and report only your `Branch:` line and that you stopped. Otherwise run `git checkout -B <that branch> <reviewed sha>`, which keeps the branch attached for cleanup and refuses to run anywhere that branch is not yours. Work only at that sha.
- Next, clear what Claude Code may have copied in from the working copy: files git ignores, and links to its folders. List what git does not track with `git status --short --ignored`, reading none of it. When an entry, without its trailing slash, is a link (`test -L <path>`), or the clean is refused, stop and report that, by its path. Otherwise run `git clean -ffdx`, then list again and stop and report any path still listed, before you read or run anything else.
- Whatever happens, the first line of your report names your worktree's branch, as `Branch: <name>`.
- Read no file outside your worktree except the paths your prompt names; nothing else under the home folder's `.claude`, which holds the user's conversations. The tools your test setup runs may use their own caches. Use and repeat nothing about the project or its user that Claude Code loaded into you from outside your worktree and those paths, such as the project's memory notes.
- Never commit, push, or touch the main working copy. A planted bug or probe lives in your worktree only; revert your last planted bug before you report. Then leave your worktree changed, so Claude Code keeps it for the lead: your failing tests uncommitted, else an untracked `project-review-seat.txt` at its root.
- Write no person's name or email from any source: commits, code, tests, sample data or docs.
- Report a secret or personal data by place and kind, never its value: a path and line, or a commit and path, and what it is ("an API key", "customer addresses").
- Quote code a line at most. Write every path relative to the repository root, in commands too.

## Test environment

Set it up inside your worktree from the project's lockfiles and tracked example settings, with the project's own install commands, and with the audit an install runs by itself turned off for every command you run, such as by setting `npm_config_audit=false`. Never copy an ignored file in from the working copy, never use its installed packages or settings, never run from it. Your shell inherits the user's environment: look at variable names only, never values, and run tests with any that point at a database or service unset. Your `Unset for tests:` line names each, and any you set to point nowhere, with that setting. Leave out tests that start or reuse the app, a browser or a server, and tests whose settings reach a database or service your worktree did not create; name each, with why. Leave out tests the project's CLAUDE.md or AGENTS.md at the reviewed sha says must not run from Claude's shell, naming each, with why; when a test command would also run them, run the test projects or files that command covers one at a time without them, and name what you ran. A database the tests create inside your worktree, or in memory, is fine. When nothing can run, test strength is "not measured", with why.

## Test strength

**Timing run**, when your prompt says "timing": set up the environment, run the test commands that can run inside your worktree twice, then a third time with a comment added to one source file the test commands build, then revert it. Pick it in the riskiest code, where the bugs will go; when nothing is built, any file there the tests load. Report the third run's time as one run, the three summary lines, the commands you ran, the tests left out with why, and the tests that failed in any timing run. Plant nothing.

**Planted bugs**, the test-strength seat: plant the count your prompt gives, in the riskiest code, one at a time, running the tests the timing lines say ran. When your prompt names a part file, the count is your own share and the seat plants only in those files, in the riskiest of them.

- A planted bug is a one-line change to behaviour (a flipped comparison, a wrong boundary, a dropped check), never a change to a test.
- One that stops the code building or loading is discarded and replaced, not counted.
- You may skip a suite that cannot run the changed code, such as TypeScript tests for a C# change; name the suites you ran.
- A bug counts as caught only by a test that passed in the first two timing runs, and only when the failing tests fail again on a rerun with the bug in place and pass again once it is reverted.
- Report each test that failed in a planted run but not on its rerun as failing only sometimes; it catches nothing.
- Revert each bug before planting the next.

Report "N of M planted bugs caught", with each missed bug's place and the kind of change.

## The seats

- **Bugs and data safety.** When your prompt names an area file, the seat reads every file in it in full and searches the whole project at the reviewed sha wherever a bug crosses area lines; without one, read the core of the code in full and the rest by risk. Say what you read in full. Look for wrong behaviour and lost or spoiled data. Prove each bug with a failing test in your worktree; one you cannot prove that way is "unproven". Score correctness, and data safety as data lost or spoiled.
- **Security.** Follow the security rules whose path your prompt gives; judge by the decisions file.
- **Structure, tests and readability.** Read the core in full and sample the rest by risk, and say what you read in full. Score structure, by the structure and sizes files and by the decisions file; tests, by whether they prove behaviour or merely run the code; readability; and the stack's own practice, how well the code follows its language's and framework's usual ways, with any CLAUDE.md or AGENTS.md judged by the docs file.
- **Test strength.** The timing run, or the planted bugs, as above.
- **History.** Read the vision, the design notes, the plans and the commit history at the reviewed sha. Name patterns in the work: work redone after the user tried it, problems found late, plans the vision does not call for, reviews that only polished wording, and checks recorded as not done. Give each its evidence (plan paths, commit shas) and the `**Forcepower:**` line of each plan it came from. Patterns are about the work: never order or group them by author.

## Scores

Each code dimension is scored 1 to 5 against the vision, with its evidence at path:line:

- 5: nothing to fix.
- 4: minor problems only.
- 3: important problems in places.
- 2: important problems throughout, or one critical, an unproven one included.
- 1: critical problems throughout.

## Severity

The plan reviewer's severity, restated for a whole project:

- **Critical**: wrong behaviour at a Hard signal's boundary in the tiers file, lost data, or a project that fails its vision's goal.
- **Important**: a concrete input that gives a wrong result, a promise in the vision the code does not keep, or a test that passes on broken behaviour.
- **Minor**: everything else.

An "unproven" finding is Critical or Important only when it names the input or sequence that would trigger it. Report defects against the vision and correct behaviour, not preferences.

## Report

```
Branch: <your worktree's branch>
### Project review: <seat>
Ran: <commands> @ <sha>
Read in full: <paths>; sampled by risk: <paths | none>
Scores, each: <dimension> <1-5>: <evidence at path:line>
Test strength: N of M planted bugs caught | not measured: <why>; each missed bug: <path:line> <kind of change>
Tests left out, each with why; the tests that failed in any timing run; the tests failing only sometimes
Unset for tests: <variable names> | none
Patterns, each: <pattern> - <evidence> - <Forcepower line>
Findings (most severe first), each:
- [Critical|Important|Minor] <path:line | commit> <one sentence> - <why it matters> - <failing test: path, command, failing line | "unproven">
Secrets and personal data, each: <place> <kind> | none
Area: <name> checked | not checked: <why>, one per area, security seat only
Works well: <one line each>
```

Leave out the lines your seat does not fill. The timing run reports `Branch:`, the heading with "test strength, timing", `Ran:`, the third run's time as one run, the three summary lines, the tests left out and failed, and `Unset for tests:`.
