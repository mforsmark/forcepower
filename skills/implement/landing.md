# Forcepower: Landing

Rarer paths are in `skills/implement/recover.md`. After acceptance the plan records one of two states:

- `**Awaiting merge:** <date>, <branch> @ <tip sha>, <PR or merge-request URL, or "local">` - pushed and waiting to be merged; a `**PR:** <url>` line is kept too.
- `**Landed:** <sha>` - the evidence test below shows the work on the default branch. `**Landed:** confirmed by the user <date>, not verified` records the user's word when the test cannot decide; it closes the plan, and the feature branch is kept.

**The evidence test**, first clause that decides; the merge itself is the evidence, never a note or a commit message:

1. A PR or merge request on the plan: its state from the host (`gh pr view <url> --json state,mergeCommit`, or the host's equivalent). MERGED is landed, with the host's merge commit as the Landed sha; OPEN is not landed; CLOSED without a merge goes on to clause 2.
2. Otherwise, after `git fetch`: the tip on the Awaiting merge line (for a leftover branch, its own tip) is an ancestor of `origin/<default>` (`git merge-base --is-ancestor <tip> origin/<default>`; the local `<default>` in a repository with no remote). An ancestor is landed, with that tip as the Landed sha.

Anything else is **unconfirmed**, including a squash or rebase merge the host does not report MERGED. A commit message naming the branch or PR, or matching files, is a hint to show the user, never evidence. Unconfirmed keeps the Awaiting merge line and the branch: tell the user what was found and ask once whether it was merged; a yes is written by Record a landing as the user-confirmed line.

## Policy

No remote: the direct merge path. With a remote, the first of these that answers decides: branch protection or required reviews on the default branch (`gh api repos/{owner}/{repo}/branches/<default>/protection` on GitHub, the equivalent elsewhere; a query that fails or is refused means protected); a CONTRIBUTING, README or repo docs line about how changes integrate; the remote host's norm (a PR or merge request). Only a policy saying direct merges are how this repository integrates takes the direct path; a non-GitHub remote is no such permission. A bare or file remote with no stated policy: ask the user once, as outcomes with a recommendation, how changes reach the default branch, and append the answer to the plan's Constraints.

## Land

Run the evidence test first: work it shows landed goes straight to After the merge, so an interrupted landing is never merged twice; anything else continues below without asking.

**Integrate first.** Before the author merges anything, fetch when a remote exists. When the default branch is already an ancestor of the feature branch and is the base on the plan's review line (Reviewed, Self-checked or Tiny review), go on. Otherwise, with a clean tree, merge the default branch into the feature branch, resolve any conflict there (ask the user only when a conflict is a product choice; one on a Follow-up line is resolved as Two marks meet in `skills/forcepower/marks.md` says), run `/forcepower:review` in final mode when the resolution changed code, with BASE = the feature tip before the merge and the conflicted files as a path filter on the package's code diff, and run the Test suite, then the code checks as `skills/forcepower/checks.md` says. Green, no worse than the Baseline: point the review line's code sha at the merge commit and its base at the default branch sha just merged, keeping its kind whatever the conflict review found; commit and go on. Red, from the Test suite or the code checks, is an integration failure, handled as `skills/implement/recover.md` says; nothing merges.

**GitHub remote.** Push the branch. When the plan already has a PR line, mark it ready again (`gh pr ready <url>`) and update the Awaiting merge tip; otherwise open the PR with the design note's Goal and the Acceptance list as its body (a record without a design note: its Goal line), plus one line saying no independent review ran when the plan is self-checked; add `**PR:** <url>` and the Awaiting merge line to the plan, commit and push. When the policy lets the author merge and the acceptance yes said you would: integrate first, push, then `gh pr merge <url> --merge` and follow After the merge. Otherwise stop: the plan stays at Awaiting merge and the closing message names who can merge it. Never open a second PR only to record that the first one merged.

**Other remote with a merge-request flow, or a bare remote someone else merges:** follow `skills/implement/recover.md`.

**No remote, or policy allows direct merge.** Integrate first. Then check out the default branch, note its sha, and `git merge --no-ff <feature>`. With a remote, push the default branch. A refused push of the merge means nothing has landed: `git reset --hard <noted sha>` takes back only this merge and the feature branch is kept; when the remote default branch had moved, integrate again, otherwise tell the user and ask how changes reach the default branch, as Policy does. Once the merge is on the default branch (pushed, or at once with no remote), follow After the merge, with the tip just merged standing for the Awaiting merge tip.

## After the merge

Only when the evidence test shows the work landed. Delete the feature branch only where everything on it landed, comparing with the tip the deciding clause proved: the PR head the host reports (`gh pr view <url> --json headRefOid`) when clause 1 found the PR MERGED, otherwise the tip clause 2 found on the default branch (the Awaiting merge tip, or a leftover branch's own tip). This holds after a squash merge too.

- **Locally:** delete it without asking when the local tip equals, or is an ancestor of, that tip.
- **On the remote:** after a fetch, delete it where the host did not, only when the remote branch's tip passes the same test, with `git push --force-with-lease=<branch>:<fetched tip> origin :<branch>` so a push since the fetch stops the delete.
- **A user-confirmed Landed line** never deletes either branch, and is no reason to offer it.
- **Otherwise** keep the branch, tell the user in one line what is on it that did not land (a commit that only records a Landed line does not count), and offer to delete it.

Then write the Landed line as Record a landing says; the plan is closed whether or not a branch was kept. A leftover feature branch, one whose plan is already closed, is never deleted without asking: it is offered for deletion only when it passes the same test.

## Record a landing

A Landed line, with the evidence sha or the user-confirmed form, goes in the first place possible:

1. On the default branch, when the policy allows direct commits: check it out, pull when a remote exists, add the line to the plan there, commit, push.
2. Else on the plan's own feature branch, while it exists locally and is kept, as a local commit.
3. Else in the first commit of the next feature branch. When `skills/forcepower/git.md` creates a feature branch, after its fetch: every plan on the default branch that has a PR or Awaiting merge line and no Landed line, and that the evidence test shows landed, gets `**Landed:** <evidence sha>`; a user's yes to "was it merged?" given in this session that had nowhere to go gets the user-confirmed Landed line. When the host cannot be reached, nothing is written and branch creation goes ahead; the next branch tries again.

Nothing is written on a guess: an open or unconfirmed plan keeps its lines.
