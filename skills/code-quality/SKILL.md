---
name: code-quality
description: Use only when the user explicitly asks for a code-quality check, of the whole project or of one area, looking for AI-written mess; never on Forcepower's own initiative, so Forcepower never starts or offers it.
disable-model-invocation: true
---

# Forcepower: Code quality

A check of the project's code for the kinds of mess AI-written code builds up across sessions, run only when the user asks, over the whole project or one area of it. Five or eleven seats, each a reviewer in its own worktree on the project's default branch, read the area in full and grade their kinds of mess 1 to 10; the lead checks, dates and follows their findings into one report whose problems become proposed pieces of work. Nothing in the project changes but the new report file: no code, test, note, plan or branch, and nothing is fixed. It is not a stage, it starts none, and it never offers the whole-project review.

## Start

Follow `skills/project-review/SKILL.md`'s Start for the **Start lists**, the **copies check**, the **reviewed sha** and the **vision**, by those names, and for nothing else there. When the fetch fails, the last fetched default branch is reviewed and the `**Reviewed:**` line says "fetch failed".

## Scope

1. For one area, send an Explorer (`skills/forcepower/models.md`) that reads only at the reviewed sha (`git ls-tree`, `git show`, `git grep`) and returns, as path pointers, the area's files and the files that call into it and that it calls. An Explorer that fails falls to the lead, as models.md's Fallback says. An area matching no files: say so and ask for another name; nothing runs. For a whole project, first look for any `docs/forcepower/reviews/*-project-review.md` at the reviewed sha or in the working copy that has an `**Areas:**` line and a `## Files by area` section, and whose `git rev-parse --verify <its Reviewed sha>^0` prints the same commit as `git rev-parse --verify <reviewed sha>^0`: its areas, files and counts are used; otherwise the project is split as `skills/project-review/areas.md` says.
2. Count each file's lines with a command at the reviewed sha, as `skills/forcepower/sizes.md`'s Counting says, unless the split already counted it.
3. Each reviewer reads at most about 5,000 lines in full. Nothing is quietly sampled: over the limit, show the areas by function with their totals and ask which runs now, recommending the one with the most commits touching its files in the last 12 months (`git log --since=<12 months before> --format=%H <sha> -- <files>`, counted) times its lines. One file over the limit is an area of its own. The others go in the report's Areas not yet reviewed. With no answer, nothing runs.
4. Then, in one message, show the files in scope, one per line with its line count, and their total, and ask, since it is the user's like anything on the Always the user's list in `skills/forcepower/tiers.md`: "5 or 11 reviewers? Five costs about what a whole-project review does, eleven a little over twice that. I recommend <N>.", N being the seat count of the area's last report, found as Previous report says, else 5. A corrected list is counted again and shown again. No answer means nothing runs, and nothing is left behind.

## Previous report

The previous report is the newest `docs/forcepower/reviews/*-code-quality.md`, at the reviewed sha or in the working copy, whose `**Scope:**` line names the same area, or whose `Files in scope` list the lead judges the same, saying which in the trend lines; with none, every trend reads "first report". Also read the newest `docs/forcepower/reviews/*-project-review.md` for its proposed pieces of work.

After Assess, look at each finding of the previous report at the reviewed sha (its cited place, or its search repeated) and count it fixed or still there, except a line holding a secret or personal data, decided by counts only (`git grep -c`), its line never printed. Each new confirmed finding whose dated commit (Assess) is already in the previous report's sha (`git merge-base --is-ancestor <commit> <previous sha>`) is "there before, found now", any other "new since", for every kind; a finding with no dated commit is decided by its search repeated at the previous sha, printing paths and counts only (`git grep -c`).

## Dispatch

Say in one line how many reviewers run, then send them in one message, each a Reviewer as `skills/forcepower/models.md` says, with `isolation: "worktree"`. With eleven, each kind is its own seat. With five, the seats are: Complex functions and Crowded files; Duplicates, Leftovers and Hidden failures; Boundaries and Change coupling; Hard to follow and More than needed; Inconsistency and Ease of change. A seat is named by its kinds. The prompt carries only these, each an absolute path or one line:

1. The absolute paths of `skills/code-quality/brief.md` (this skill's base directory plus the file name) and `skills/project-review/brief.md`, to read first and follow.
2. The seat's kinds.
3. The reviewed sha.
4. The absolute path of a scratchpad file listing the files in scope and the files to search, relative to the repository root.
5. The vision paths, relative to the repository root, read inside the seat's worktree.
6. The absolute paths of `skills/forcepower/tiers.md`, `skills/forcepower/structure.md`, `skills/forcepower/sizes.md`, `skills/forcepower/docs.md` and `skills/forcepower/decisions.md`.

Nothing else: no account of the project, no view on what the check will find. Keep each dispatch result's worktree path and branch, when it names them, for Cleanup.

## A seat that fails

A seat that returns nothing, returns a report without its `### Code quality:` heading, or no longer exists is sent once more. When it fails again, its kinds are "not graded", with why, in the report and the read-back. For these seats this replaces models.md's pointer to `skills/forcepower/no-reviewer.md`: no kind moves to another seat, and the lead never stands in. The model chain in models.md's Fallback still applies, and a seat that ran on a smaller model is named in the `**Seats:**` line. When every seat fails, no report is written, the user is told, and Cleanup still runs.

## Assess

Keep every seat and its worktree until assessment is done. Follow `skills/project-review/SKILL.md`'s Assess for reading every cited line at the reviewed sha, except a line holding a secret or personal data, for confirming a secret or personal data by line numbers only, and for repeating a test in the seat's own worktree, as the project review brief's Test environment says, with the same variables unset. Merge duplicates. Repeat each Critical or Important finding's evidence; one that cannot be repeated is "unproven". A style preference or a request for more structure is not a finding. Fix nothing. Read each seat's `Ran:` line: a command that reads or runs outside the seat's worktree, beyond the paths its prompt names and the project's locked packages installed from their usual sources, prints commit authors, or reaches a database or service is named on the `**Seats:**` line and in the read-back by its seat, the Hard rule it broke and what it did, never by its output or an absolute path.

**Grades.** Grade each kind by `skills/code-quality/brief.md`'s Grades section, from the confirmed findings and the files each touches. A grade the lead moves shows both, as "seat N, lead M: why".

**Dating.** Each confirmed finding's commit is `git blame --root -l -s -w -M -C10 -C -C -L <line>,<line> <sha> -- <path> | cut -d' ' -f1`, which prints the full commit alone: no author, no time, never the line, which may hold a secret, and never blame's `^` form for a line from the first commit. It follows short lines a restructure moved, so moved code keeps its older date. For Duplicates the newer copy's line is dated by `git blame --root -l -s -w -L <line>,<line> <sha> -- <path> | cut -d' ' -f1`, which follows no moved or copied line, in the same file or another, so a copy is dated by the commit that made it. Crowded files, Change coupling and Ease of change findings are "origin not known". The lead reads no author anywhere.

**Origin**, in this order:

- A commit made before any file under `docs/forcepower/` existed: "before Forcepower".
- A commit on the default branch's own line (listed by `git rev-list --first-parent <sha>`): a direct commit, a squashed merge or a fast-forward, "not traced to a piece of work".
- Otherwise, the merge that brought it onto that line is the oldest merge descended from it that is on that line, `git rev-list --merges --ancestry-path <commit>..<sha> | grep -Fx -f <(git rev-list --first-parent <sha>) | tail -n 1`, so a feature branch's own merges are skipped. An empty result is never passed to `git log`: the finding is "not traced to a piece of work". Read the merge's subject alone, with the owner cut out by the command itself (`git log -1 --format=%s <merge> | sed -e 's#from [^/]*/#from #' -e 's# of .*##'`), the owner never written anywhere, and keep only the branch name: the part after `from ` in a pull request merge, or the name inside `Merge branch '...'`, whose ` of <url>` the command drops. A design note or Tiny record at the reviewed sha whose `**Branch:**` line names that branch before its first comma gives "built with Forcepower <version>" from its `**Forcepower:**` line, or "built with Forcepower, version not recorded" when it has none.
- Any other (a branch no note names): "not traced to a piece of work".

"Not traced to a piece of work" is counted on its own and never mapped to a rule.

**About Forcepower.** For each kind of mess that came through Forcepower, read the installed plugin's skills folder (this skill's base directory's parent) and write either "rule <file and rule name> was in force and did not stop it" or "no rule covers <kind>", with the count and the version. The lead never forces a match.

## Report

Write `docs/forcepower/reviews/<YYYY-MM-DD>-code-quality.md` in the working copy and leave it uncommitted. When that name is taken, in the working copy or by any commit (`git log --all -1 --format=%H -- <path>`), use `<YYYY-MM-DD>-<N>-code-quality.md` with the lowest free N from 2, as the project review's Report names its files.

- Header: `**Reviewed:**` the default branch at the reviewed sha, the Forcepower version as `Forcepower <x.y.z>` (from `.claude-plugin/plugin.json` beside the installed plugin's skills folder), and "fetch failed" when it did; `**Scope:**` the area's name, or "whole project"; `**Coverage:**` the files and lines read in full, of those in scope; `**Seats:**` 5 or 11, their model, any kind not graded, with why, and any seat that broke a Hard rule, as Assess gives it.
- Also in the header, `**Disclosure:** ask before committing on a public repository` on the project review's trigger, as `skills/project-review/SKILL.md`'s Report gives it, never narrowed by severity, proof or seat.
- **Verdict**, two or three sentences, then the fixed line: Not checked here: test strength and test quality, bugs, and security beyond what the reviewers happened to meet; the whole-project review checks those.
- **Grades**: each kind as `<kind> <1-10>` or "not graded" with why, what it costs the user in one sentence, and its evidence; there is no combined grade. A grade trend, as "6 → 4", only when the previous report had the same scope and seat count.
- **Since the last report**: fixed, still there, new since, and there before and found now, per kind, or "first report".
- **Tool counts**: beside the previous report's, or "none set up", or "not run" with why.
- **Findings**, ranked by severity, each confirmed or unproven, with its kind and place.
- **Old mess and new**: the four origin counts, and the findings whose origin is not known.
- **What works well.**
- **About Forcepower**, as Assess gives it.
- **Proposed pieces of work**, ranked by the likely next changes Ease of change traced, each one line the user can hand to `/forcepower:brainstorm`, saying whether any test calls the place. Every confirmed Critical or Important finding is in one, so is every unproven Critical, its line starting with proving it, findings in the same file or job gathered into one; one piece per kind gathers its Minor findings; one sets up a missing linter, type checker or dependency rule. A crowded file's piece is worded as a restructure request. An Inconsistency piece chooses one way and records it where every later session reads it. A piece the newest project review report already proposes is marked "already proposed", not listed as new. On a report with a Disclosure line, each piece for a security finding says what is made safe, never how to get in.
- **Areas not yet reviewed**, with their totals, when the whole project was split.
- **Files in scope**, last, one per line with its count.

The lead's own rules for the file, which the read-back follows too: it names no person and quotes no email address from any source; it gives a secret or personal data by place and kind, never its value; it quotes code a line at most; it writes every path relative to the repository root, and no absolute path appears anywhere in it; the About Forcepower section holds no project path, code or finding text, and no line tied to a security finding, so it alone can be passed on.

## Cleanup

Follow `skills/project-review/SKILL.md`'s Cleanup, as written, for every seat, once assessment is done or no report will be written.

## Done when

Cleanup has run and the read-back tells the user, in product terms:

- the verdict;
- the grades, each with what it costs, and the since-the-last-report and origin counts;
- every secret found, by place and kind, with "rotate it", whatever its rank, and the three most serious other findings;
- the ranked pieces of work, none started until the user picks one;
- anything not graded, with why, any seat that broke a Hard rule, and every command Cleanup left for the user.

It says that only the About Forcepower section is meant to be passed on, and that the report is saved and will be committed with the next piece of work, or, with a Disclosure line on a repository that is public or whose visibility cannot be checked, only on the user's yes. With a Disclosure line it also says that if the repository is public, fixing a finding publishes the fix's note and pull request. When every seat failed, it says no report was written.
