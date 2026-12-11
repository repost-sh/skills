# Job: write trace

Read-only. At most 4 tool calls per entity. Return the table and nothing else. Never drop an entity.

Input: up to eight entities with their state fields, the store's write idiom, and where the codebase keeps its data-access code.

## Do

For each entity:

1. Search for the write idiom on that entity.
2. Search for each state value by name.
3. Follow each write up to the business function that commits it: when that function returns, the change is in the store. That function is the row, once. A data-access function, a shared helper, a step inside another function's transaction and a caller that only delegates are never rows.

Bulk updates, upserts, database triggers and ORM lifecycle hooks are writes.

## Return

One row per write. A state field with no write: one row with "no writer found".

| Entity | Change | File, function | Triggered by | Marks the occurrence | Runs after it today |
|---|---|---|---|---|---|
| `Order` | `status`: `PROCESSING` → `COMPLETED` | `orders/complete.go`, `Complete` | Provider callback | `OrderStatusLog.id` | `notifyOrderCompleted` |

| Column | Holds |
|---|---|
| Change | `created`, `deleted`, or the field with its old and new values |
| File, function | The business function that commits the change, with its path from the service directory |
| Triggered by | An API route, an inbound provider webhook, a job or a staff action |
| Marks the occurrence | A value this function commits that differs each time the change happens: the id of a row it writes with it, a version, a committed timestamp. Or `none` |
