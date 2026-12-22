# Forcepower: Recovery and other remotes

The rarer landing paths: a remote with a merge-request flow other than GitHub, an integration failure, and Recover. The evidence test, Integrate first and After the merge are in `skills/implement/landing.md`.

## Other remote with a merge-request flow

Push the branch, open the merge request with the host's tool when one is installed (`glab`, for one), else tell the user in one line where to open it and what to paste; record the Awaiting merge line with the URL or "local" and push the plan. Merge only when the policy allows the author to and the yes said you would, after integrating first. A bare remote whose answer was "someone else merges": push the branch and record Awaiting merge with "local".

## Integration failure

The feature branch passed alone but fails the Test suite, beyond the Baseline, or its code checks once the default branch is merged in; a Tiny record's code checks are judged by the Tiny rule in item 3 of `skills/forcepower/checks.md`. Nothing is merged into the default branch, pushed to it or deleted. On the feature branch: remove the Accepted line (the yes covered the code as it was), append a task `Integrate with <default> @ <sha>` with a tier and the failing summary line, of the Test suite or of each red code check, in its Delivers, commit, and push the branch when it already has a remote; mark an open PR or merge request as a draft (`gh pr ready --undo <url>`, or tell the user where) so nobody merges it red. Tell the user in one line that the change works alone but not with the latest <default>, and that the fix will come back to them for a yes. Then diagnose that task as implement's Diagnose says; its fix runs through Each task and Finish, so the review covers it and the yes is asked again.

## Recover

The router loads this section for a plan with a PR or Awaiting merge line and no Landed line. Reuse the evidence result the router already has, else run the evidence test. The user is **continuing this plan** when their request is to carry it on: they named it, or asked to continue with its branch checked out. Any other request reaches it on the way to other work, and nothing is merged, integrated or diagnosed here.

- **Landed:** follow After the merge, which ends by writing the Landed line through Record a landing; then give the closing message from On the yes in `skills/implement/accept.md`, with its Rollout offer as one line the user can take up later.
- **Open, reached on the way to other work:** one line on who can merge it.
- **Open, while the user is continuing this plan:** integrate first, push, then merge and follow After the merge, only when the Accepted line says Claude merges and Policy in `skills/implement/landing.md`, re-run now, still allows the author to merge. An Accepted line naming no merger is left for a maintainer to merge. In every other case, integrate first and push when it is behind or conflicting, tell the user who can merge it, and stop. An integration failure runs as Integration failure above.
- **Unconfirmed:** ask once whether it was merged, in the same message as the start of any request the user made, so the request does not wait; the branch stays either way. When the PR was closed without a merge and the user says it did not land, offer, with a recommendation, to reopen it or to abandon the plan. A yes is written through Record a landing.
- **Abandoned while awaiting merge:** close the PR or merge request (`gh pr close`, or tell the user where to close it) so nobody merges abandoned work.
- **Host or `gh` unreachable, or the fetch fails:** one line saying the state cannot be confirmed right now; never assume either way. Stop only when the user asked about this plan.

Each bullet reached on the way to other work ends by handing back: then the router carries on with the request.
