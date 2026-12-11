# Job: pages check

Read-only. Fix nothing. Return one row per check: its number, `pass`, `fail` or `not run`, and the command or the file and line that shows it.

Input: the path of `send-design.md`.

| # | Check | How |
|---|---|---|
| 10 | The portal route is safe | It refuses an unauthenticated request, takes the customer id from the source its Portal access row names (the session for a user's own party, the path behind the row's permission check for another party), sends `readOnly: true` for the spec's read-only roles, and returns only `{ url, token }`. Each route has a test of the first three |
| 11 | The pages are the spec's | Every row of the spec's UI table has its route and its navigation entry in the named app, renders the block or frame `surface` the row names, calls the portal access route of the row's audience, and is limited to the roles of "Shown to". No webhook page exists that the table lacks |
