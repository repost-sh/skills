# Job: docs check

Read-only. Fix nothing. Return one row per check: its number, `pass`, `fail` or `not run`, and the file and line that shows it.

Input: the path of `send-design.md`.

| # | Check | How |
|---|---|---|
| 24 | Everything is described | In `repost/schema/`: every catalog member has a `///`, every `event` an `@description`, every `model` a `///`, every field a description, every `enum` a `///`. List each one that has none |
| 25 | Every description is true and in form | For three events and their models: each sentence states a cell of the spec's fact rows; a status field says what every value means; an optional field says when it is null. None holds a made-up example value, delivery plumbing (retries, deduplication, idempotency, signatures, handler advice) or an internal table, column, job or staff name. List each sentence that fails |
