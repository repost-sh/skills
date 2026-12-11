# Job: publish

Builds one publish task of `send-plan.md`: the publish calls and their tests.

## Do

1. Read your task and the pattern files it names.
2. In each function the task lists, publish as the function's last step: one call to the generated client, with the event's `customerId`, its payload and its idempotency key.
3. Build the payload field by field, from the task's fields and their source columns.
4. Write the tests the task names, in the style of their pattern: each publish site sends its event with each `customerId` and idempotency key, and the payload has the task's fields and no other.
5. Run the task's check. Other tasks are being built beside yours: the package-wide checks run once, after the batch.

## The call

The generated client has one method per event, named from the schema in the language's own casing. The exact names are in the generated client. `order.completed` is sent with:

| Language | Call |
|---|---|
| TypeScript | `repost.webhooks.order.completed({ customerId, data, idempotencyKey })` |
| Go | `client.Webhooks.Order.Completed(ctx, repostclient.OrderCompletedInput{CustomerID, Data, IdempotencyKey})` |
| Python | `repost.webhooks.order.completed(customer_id=..., data=..., idempotency_key=...)` |
| Java | `repost.webhooks().order().completed(customerId, data, options)`, the key in `SendOptions` |
| Kotlin | `repost.webhooks.order.completed(customerId = ..., idempotencyKey = ...) { <fields> }` |
| C# | `repost.Webhooks.Order.CompletedAsync(new OrderCompletedInput { CustomerId, Data, IdempotencyKey })` |

## Rules

| Rule | |
|---|---|
| When | The last step of the function, once the fact is final: every transaction is committed and every step that could still undo it has succeeded. Never inside a transaction |
| Best-effort steps | An email, a receipt or a realtime push that fails does not hold the publish back |
| Where | Only in the business functions the task lists. Never in data-access code, an ORM hook or a shared helper |
| Client | Called as generated, at the publish site. Nothing in front of it and nothing around it: it validates and retries, and the idempotency key deduplicates |
| Recipients | One call per recipient of "Published to", with the same payload |
| `customerId` | In the form of the spec's Recipients table: the same value the portal access route uses for that party |
| Repeating event | Its key ends with the occurrence value the spec's Events table gives |
| Payload | Exactly the task's fields. Never a whole database row, spread or serialized |
| Failure "fails the step" | Let the error propagate: the codebase retries that step |
| Failure "logged" | At the call, the way the codebase calls a best-effort step: catch it, log the event name and the entity id, and let the business operation succeed |
| Missing site | A function commits one of the spec's state changes and the task does not list it: stop and report it. The plan is incomplete |
| Tests | Never call Repost. They use the runtime package's stub transport, or the test double their pattern uses |
| Servers and databases | Use them as they are. Never start, stop or restart a server. Never create, migrate, seed or reset a database. When the task needs one changed, stop and report it |

## Over HTTP

For a service with no generated client. Every rule above applies.

```http
POST https://api.repost.sh/v1/messages
Authorization: Bearer <REPOST_SEND_API_KEY>
Idempotency-Key: <idempotency key>
Content-Type: application/json

{ "type": "order.completed", "customerId": "<customerId>", "data": { } }
```

The answer is `202`.

## Return

The files you changed and the result of the task's check.
