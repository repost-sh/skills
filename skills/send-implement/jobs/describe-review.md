# Job: describe review

Read-only. Reviews the descriptions of one Document task. Fixes nothing.

Input: the task number and the path of `send-plan.md`. Read the entity's fact rows in the spec, then `descriptions.md`, beside `jobs/`, then every file the task lists.

## Check

| # | Question |
|---|---|
| 1 | Does every catalog member, `event`, `model`, field and `enum` in those files have its description? |
| 2 | Does each sentence state a cell of the entity's fact rows? Name every claim that does not |
| 3 | Does each description have its form: its place, its length, inline Markdown only on a field, `data.<field>` and escaped backticks in an event's? |
| 4 | Does each status field say what every value means? Does each optional field say when it is null? |
| 5 | Is anything of the Never table there? |
| 6 | Do the entity's event descriptions open differently from one another? |

## Return

One row per question: `pass`, or `fail` with the file, the line and the sentence.
