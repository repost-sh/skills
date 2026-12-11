---
name: send-verify
description: Use after send-implement, or to check an existing Repost Send integration against its send-design.md.
---

# Send verify

Proves the codebase does what `send-design.md` says, check by check, with evidence.

## Steps

1. Find `send-design.md` with one search. None: stop and say so.
2. Read its Verification table: it names the proofs the user chose. No table: ask the user which they want (question 9 of `send-design`).
3. Tell the user which checks you will run and which you will not.
4. Run the code checks and the docs check: five job cards of the table below.
5. Run the gates.
6. Run `jobs/delivery.md` when the spec chose real deliveries.
7. Run `jobs/browser.md` when the spec chose the pages in a browser.
8. Report.

Job cards are in `jobs/`, next to this file.

| Job card | Checks |
|---|---|
| `jobs/schema-check.md` | 1 to 3, 27 |
| `jobs/publish-check.md` | 4 to 6 |
| `jobs/privacy-check.md` | 7 to 9 |
| `jobs/pages-check.md` | 10, 11 |
| Gates, below | 12 |
| `jobs/delivery.md` | 13 to 20 |
| `jobs/browser.md` | 21 to 23, 26 |
| `jobs/docs-check.md` | 24, 25 |

- Code checks, with the docs check: five subagents in one batch. `subagent_type` is `general-purpose`, `prompt` is `Read <path of the job card> and do that job. Spec: <path of send-design.md>.`
- Gates, delivery and browser are yours.

## Gates

Check 12. Run the format check, the package-wide checks, lint and tests of every package the integration touches. Then run check 1 again: a formatter must not have changed `repost/migrations/`.

## Results

| Result | When |
|---|---|
| `pass` | The command ran and shows it, or the file and line shows it |
| `fail` | It does not |
| `not run` | You did not run it. Give the reason and what is needed |

- A check that names a command passes only when the command ran.
- A weaker check never stands in for a check. A component test is not a page opened in a browser. A stubbed browser capability is not a signed-in user. A mock is not a delivery.

## Failures

| The fix | Do |
|---|---|
| Stays inside the spec | Fix it, run the check again, record both results |
| Would change the spec | Leave the code. Report the failure |

## Conduct

| Rule | |
|---|---|
| Commands | Run in the foreground. Run `repost schema` commands from the directory that holds `repost/` |
| Servers and databases | Use them as they are. Never start, stop or restart a server. Never migrate, seed or reset a database. Not running: ask the user |
| Accounts | Sign in with the account the spec names. None: ask |
| Keys | Never print a key's value |
| Production | Never publish to, deploy to or create anything in a production environment |

## Report

```text
Send verification: Verified | Not verified
Passed    <count>
Failed    <check numbers>
Not run   <check numbers>
```

| # | Check | Result | Evidence |
|---|---|---|---|

For each failed check and each check not run: what is needed to finish it.
