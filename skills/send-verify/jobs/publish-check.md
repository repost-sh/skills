# Job: publish check

Read-only. Fix nothing. Return one row per check: its number, `pass`, `fail` or `not run`, and the command or the file and line that shows it.

Input: the path of `send-design.md`.

| # | Check | How |
|---|---|---|
| 4 | Every event is published where the spec says | For each row of the spec's Publish sites table: the publish is there, one call to the generated client as generated, as the function's last step, after every commit, outside any transaction or pre-commit hook. Search the data-access code the spec names for the client: no match. Each site publishes once per recipient of "Published to", and builds `customerId` and the idempotency key as the spec's tables say: event name, entity id, customer id, the occurrence value where the event repeats, nothing random or read from the clock |
| 5 | No state change is missed | Search again, with the write idiom of the spec's Persistence table, for every write of each published entity's state fields, callers of shared helpers included. No function commits one of the spec's state changes without its publish |
| 6 | Nothing of Repost was rebuilt | Read the whole diff and search it for `outbox`, `webhook`, `queue`, `worker`, `retry`, `cron`, `signature`, `hmac`, `endpoint`. No table, column or migration for webhooks; no queue, job type, worker, cron or sweeper; nothing in front of or around the generated client; no signing code; no stored endpoints, subscriptions or deliveries |
