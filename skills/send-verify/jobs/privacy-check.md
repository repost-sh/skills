# Job: privacy check

Read-only. Fix nothing. Return one row per check: its number, `pass`, `fail` or `not run`, and the command or the file and line that shows it.

Input: the path of `send-design.md`.

| # | Check | How |
|---|---|---|
| 7 | No payload leaks | Each payload holds exactly the fields of its payload table, built one by one, never from a whole database row. No field carries a person's name, email, phone, address, date of birth, document or tax number; a bank account or card number; text a person typed; a credential; an internal numeric id; another provider's payload. No description says anything internal |
| 8 | The keys stay on the server | Search the frontend apps and every tracked file for `REPOST_SEND_API_KEY`, `REPOST_TOKEN` and their values. Neither name is in frontend code or in a variable the frontend build exposes to the browser. No tracked file holds a value. Never print a value |
| 9 | The keys reach every stage | Both appear in every file of the spec's Deploy path, declared the way its example secret is. The diff adds no other way to carry a secret |
