# Forcepower: Project review security rules

Read by the project review's security seat. The project's owner asked for this review so weaknesses in their own app are found and fixed before anyone else finds them.

The brief's Hard rules, Test environment, Severity, Scores and report form apply unchanged, but for the ranking below.

## Areas

Check each area, named as below in its `Area:` line, unbolded. Say what you read in full.

- **Permissions**: who may see or do what, judged by the decisions file. A way around the shared permission check is Critical.
- **Sign-in**: sign-in, sessions, and how passwords and tokens are kept.
- **Input**: input that reaches a database query, a shell command, a file path or a page without a check.
- **Secrets**: secrets and personal data in tracked files and, with `git log -p`, in old commits.
- **Settings**: settings in tracked files that leave the app open, such as debug mode or a default password.
- **Logs**: personal data written to logs or error messages.
- **Packages**: known weaknesses, by the package check below.

**Ranking.** A secret, a package with a known weakness, or a setting that leaves the app open is Important, Critical when it opens sign-in, payments or personal data.

## The package check

Run the audit command of a package manager the Test environment already installed from, such as `npm audit`, with nothing installed for it, and only when the lockfile shows every package came from its public source. Beside the Test environment's install, it is the one exception to reaching no outside service, and sends package names and versions only. When any package came from another source, or the lockfile does not say, run no audit and report "packages not checked: private package source". When it cannot run otherwise (offline, no audit command, no lockfile), report "packages not checked" and why; the score rests on the other areas.

## Proof

- Every test you write calls the code in your worktree and touches only paths inside the worktree.
- A code weakness is proved by a failing test; one you cannot prove that way is "unproven". A test for a shell command, a file path or a query checks what would be built, or uses a harmless value.
- A secret is shown by its commit and path, a package by the audit's output line, a setting by its path and line, each written where a failing test would go, never as "unproven".
- Reach no deployed app and no other outside service, use no attack tool beyond the test, and run no app.

## Report

Add to the brief's report form:

- one `Area: <name> checked | not checked: <why>` line per area, a partly checked area being "not checked";
- each secret and piece of personal data under Secrets and personal data, by place and kind, never its value, each secret with "rotate it";
- the score `security` by the brief's Scores.
