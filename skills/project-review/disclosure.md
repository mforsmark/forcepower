# Forcepower: Committing a project review report

Read at branch creation, from `skills/forcepower/git.md`, for each uncommitted project review or code-quality report that has a `**Disclosure:**` line, names no version, or comes from before 3.9.0, to decide whether it is committed.

- **Older reports.** A report whose `**Reviewed:**` line names no `Forcepower <x.y.z>`, or one below 3.9.0 compared as numbers (3.10.0 is above), counts as having the line: its secrets carry no marker.
- **Check the visibility** of each url `git remote get-url --push --all origin` prints: `gh repo view <url> --json visibility`. Every one PRIVATE or INTERNAL: commit the report as today. A repository with no remote: commit it as today.
- **Otherwise ask.** Any PUBLIC, no answer, `gh` missing, or a remote other than GitHub, remotes but no `origin` included: ask the user before committing. Say in plain terms that anyone on the internet could read where the app is weak until it is fixed, and that a fix's note and pull request go public when its branch is pushed. Recommend keeping the report on this computer until the fixes land. Two reports are asked about in one question.
- **The answer.** A yes commits the report in the branch's first commit; anything else leaves it uncommitted, and the branch is created anyway. Say either outcome in one line. One left uncommitted is asked about again at the next branch creation.
- **Nothing else changes.** Landed lines are recorded as today; an approved design note is committed as approved.
