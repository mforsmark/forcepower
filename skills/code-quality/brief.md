# Forcepower: Code-quality brief

Read by the code-quality seats; the lead reads only its Grades, for Assess. Your prompt names this file and `skills/project-review/brief.md` by absolute path, with what differs per run: your seat's kinds, the reviewed sha, a file listing the files in scope and those to search, the vision paths, and the paths of the tiers, structure, sizes, docs and decisions files. Everything else a seat needs is here.

## Hard rules and Test environment

Follow the Hard rules and the Test environment of `skills/project-review/brief.md`, with four differences: the marker file you leave is `code-quality-seat.txt`, your report is headed `### Code quality: <seat>`, nothing is planted or timed, and a refused clean need not stop you when there is nothing to clear. When `git clean -ffdx` is refused, list again with `git status --short --ignored --untracked-files=all`, which no git setting can hide: when it lists nothing, go on and say so in your report. With anything listed, the refused clean still stops you. Read every file in scope in full, and say what you read. Search the whole project, at the reviewed sha, wherever your kind crosses area lines, such as a copy elsewhere or a caller outside the area. A finding is a problem shown in the code, never a style preference or a request for more structure.

## The kinds

Your prompt names one, two or three of these. Each finding gives its evidence as the kind says.

- **Complex functions**: many branches, deep nesting, long functions and long parameter lists. Evidence: the counts, judged by the sizes file.
- **Crowded files**: a file holding three or more separate jobs, as the structure file counts a job, with its size as a pointer. Evidence: each job and the line count, by the structure and sizes files.
- **Duplicates**: the same job done twice, worst when two copies of a rule have drifted apart. Evidence: both places, and for a drifted copy a test in your worktree giving different answers for the same input.
- **Leftovers**: code, files, settings and packages nothing uses, and unfinished work on a live path (stubs, to-do branches, sample data a real screen shows). Evidence: a whole-project search finding no caller, or the linter's line; unfinished work also shows the live path that reaches it.
- **Hidden failures**: errors caught and dropped, catch-all handlers, and silent fallbacks or defaults that turn a failure into wrong data or a false success nobody sees. Evidence: a test in your worktree that makes the failure happen and shows the code reporting success or wrong data; where no test can, the catching line beside what it drops, marked unproven.
- **Boundaries**: parts depending on what they should not, a decision or permission check anyone can get around, circular dependencies, a stable core depending on parts that change often. Evidence: the crossing import or call line, judged by the structure file and by the decisions file as it applies to every project review.
- **Change coupling**: files in unrelated parts that keep changing together, and the parts that change most and are also most complex, over the last 12 months of history, or all of it when shorter. Evidence: commit counts and shas. Read which files changed together, never who changed them: use `git log --format=%H --name-only <reviewed sha>`, with `--since` for the 12 months, and print no author or message.
- **Hard to follow**: names and comments that say other than the code does, and unexplained magic values. Evidence: the name or comment beside the contradicting code.
- **More than needed**: layers, options and frameworks with one user. Evidence: the single user.
- **Inconsistency**: the same thing done several ways. Evidence: each way with its places.
- **Ease of change**: two or three likely next changes from the vision, each traced to the places it would touch. Evidence: each traced change and its places.

## Severity

- **Critical**: a decision or permission check anyone can get around (the decisions file); two copies of a rule at a Hard signal in the tiers file giving different answers; or a failure dropped at such a signal.
- **Important**, per kind: Complex functions, a function past its function size in the sizes file with deep nesting; Crowded files, a file past its Check size holding three or more jobs; Duplicates, a drifted copy; Leftovers, unfinished work on a live path, or an unused package; Hidden failures, a failure dropped on a path that saves, sends or shows data; Boundaries, another crossing the decisions file names, or a circular dependency; Change coupling, two unrelated parts changed together in five or more commits; Hard to follow, a name or comment that says the opposite of what the code does; More than needed, a layer every call passes through to reach one user; Inconsistency, three or more ways of doing one thing; Ease of change, a likely change touching five or more places.
- **Minor**: everything else.

Each finding names every file it touches, so the extent can be counted for the grade.

## Grades

Each kind is graded 1 to 10 by the share of the files in scope its confirmed findings touch:

- 10: none.
- 9: under 5% of the files in scope.
- 8: under 10%.
- 7: under 20%.
- 6: under 30%.
- 5: under 40%.
- 4: more.

An Important finding caps the grade at 7, a Critical at 5, and an unproven Critical too, its evidence reading "unproven Critical at <place>". Critical findings in 10% of the files or more give 3, in 20% or more 2, in 40% or more 1. Ease of change is graded by the places the worst traced change touches instead: 10 for one, a point less for each place more, never below 1. Each grade carries one sentence on what it costs the user, such as "a fix in one place can miss its copy". A kind that could not be judged is "not graded", with why.

## Tools and tests

The seat holding Leftovers sets up the Test environment and runs the project's own linter and type checker over the files in scope, with the same variables unset as for tests, naming them on its `Unset for tests:` line; Tool counts come from that seat alone, as pointers. A dependency rule is an import or layer rule the project's own tools enforce, such as a lint rule limiting imports or an architecture test; say whether there is one. With eleven seats, the Duplicates and Hidden failures seats also set up the Test environment, only when a finding needs a test. No other seat installs anything. A database container counts as a service your worktree did not create, whether it is running or you would start it: leave out the tests that need one, and name them. A seat that needs a test finds the test commands at the reviewed sha as the project review's Start finds them: every command on the newest plan's `**Test suite:**` line, else the repository's scripts and docs. Of the project's own tools, a tool that sends code to an outside service is not run; name it. When the tools or tests cannot be set up, the findings that need a test are unproven and the tools are "not run", with why.

## Report

```
Branch: <your worktree's branch>
### Code quality: <seat>
Ran: <commands> @ <sha>
Read in full: <paths>; searched beyond the area: <what, where | none>
Grades: <kind> <1-10 | not graded: why>: <what it costs the user, one sentence>: <evidence at path:line>
Tool counts: <tool> <count> | none set up | not run: <why>, Leftovers seat only; dependency rule: <where | none>
Unset for tests: <variable names> | none
Findings (most severe first), each:
- [Critical|Important|Minor] <kind> <path:line | commit> <one sentence> - <files it touches> - <evidence | "unproven">
Secrets and personal data, each: <place> <kind> | none
Area: <security area> met at <path:line>, one per security area a finding is in (who may see or do what, sign-in, input, secrets, settings, logs, packages) | none
Works well: <one line each>
```

One `Grades:` line per kind your prompt names. Leave out the lines your seat does not fill.
