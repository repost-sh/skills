# Job: delivery

Sends real events through Repost in the spec's development environment and confirms they arrived: one event, or every event of the flows the spec chose, in each flow's order.

## Before

| Needed | Check |
|---|---|
| A signed-in CLI | `repost auth status`. An environment token cannot read messages and deliveries |
| The development environment | `repost send environments list` shows the name the spec gives |
| Both keys in the service's local env file | `REPOST_SEND_API_KEY` with the `publish` scope, `REPOST_TOKEN` with the `manage` scope. Never print them |

- One is missing: record checks 13 to 20 as `not run`, name what is missing, and tell the user how to provide it.
- These checks create a schema deployment, a customer, an endpoint and a message. Tell the user what you will create and where, and wait for a yes.

## Checks

| # | Check | How |
|---|---|---|
| 13 | The schema deploys | `repost send event-types list <env>` first. The environment has event types the schema lacks: stop and ask whether to extend the schema, replace the catalog or use another environment. Then `repost schema migrate deploy --environment <env> --dry-run`, then the same without `--dry-run`. Never `--force` without the user's yes |
| 14 | A receiver exists | `repost bucket create send-verify --json`: the receiver URL is `https://` plus the bucket's domain. For each Repost customer the events publish to, the test account's `customerId`s or `send-verify` for a fixture: `repost send customers upsert <env> <customerId>`, then `repost send endpoints create <env> <customerId> --url <receiver URL>` |
| 15 | The application publishes | Publish each chosen event through the application's own path: the spec's "How to trigger each event locally", or a short script that runs the business operation with a fixture row for the customer `send-verify`. Neither is possible: `repost send messages publish <env> send-verify <event> --data @payload.json --idempotency-key verify-1`, and record that the application's own path was not exercised |
| 16 | Repost accepted it | `repost send messages search <env> --customer <customerId> --json` lists each message with the right type, once per recipient of "Published to" |
| 17 | It was delivered | `repost send messages deliveries <env> <message id> --json` shows a successful delivery. `repost send deliveries attempts <env> <delivery id> --include-bodies --json` shows a 2xx attempt |
| 18 | The body is the spec's | `repost events search --bucket send-verify --json`: the received body's `type` is the event's name and its `data` has exactly the spec's fields |
| 19 | A repeat is not sent twice | Publishing again with the same idempotency key returns the same message id |
| 20 | Portal access works | The application's portal route, called as a signed-in user, returns a `url` and a `token` |

## After

1. For each customer check 14 created: `repost send customers get <env> <customerId> --json` for its revision, then `repost send customers delete <env> <customerId> --expected-revision <revision>`. That removes the customer and its endpoint.
2. Tell the user that the bucket `send-verify` and the published messages remain, with the message ids.
