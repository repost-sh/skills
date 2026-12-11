# Job: review

Read-only. Reviews one finished task against `send-plan.md`. Fixes nothing.

Input: the task number and the path of `send-plan.md`. Read the task, then every file it lists.

## Check

| # | Question |
|---|---|
| 1 | Does every file the task lists exist, changed as the task says? |
| 2 | Is every name the task's: files, declarations, functions, events, fields, variables? |
| 3 | Does each new file follow its pattern file's structure, naming and error handling? |
| 4 | Is every publish one call to the generated client, as generated, as the last step of a business function the task lists, outside any transaction and outside data-access code? One call per recipient, with the spec's `customerId` form and the plan's idempotency key? |
| 5 | Does every payload hold exactly the task's fields, built one by one, never from a whole database row? |
| 6 | Do those files add anything from the never-build list: a table, column or migration for webhooks; a queue, job, worker or cron; anything in front of or around the generated client; signing code; stored endpoints or deliveries? |
| 7 | Is a key's value, or a key name in frontend code, anywhere in those files? |

## Return

One row per question: `pass`, or `fail` with the file and line and what the task says instead.
