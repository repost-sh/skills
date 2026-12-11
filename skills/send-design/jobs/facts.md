# Job: facts

Read-only. At most 25 tool calls. Return the two tables and nothing else.

Every cell is what the code shows, with its file and line. Where the code shows nothing, write `unknown`. Never fill a cell from a name.

Input: one entity, its events with the function that commits each, and its proposed payload fields with their source columns.

## Read, in this order

1. What the application's customers already see of the entity: its API response type, and any description, label or help text on it.
2. Its schema declaration: types, comments, defaults, nullability.
3. The validation of each field: format, id prefix, unit, precision, allowed values.
4. Each function that commits one of the events: its condition, what the same commit sets, what it leaves unset, what it starts next.
5. For a status field: every value, and the function that sets it.

## Return

| Field | Is | Format | Set when, null when | Evidence |
|---|---|---|---|---|
| `completedAt` | The time the carrier confirmed the delivery | UTC timestamp | Set by `complete`; null in every other status | `orders/complete.go:212` |
| `status` | Where the order stands. `PROCESSING`: handed to the carrier. `COMPLETED`: delivered. `RETURNED`: sent back by the recipient | One of the listed values | Never null: the column is required | `orders/status.go:8` |

| Event | Happens when | True in the payload then | Can repeat | Not this event when | Followed by | Evidence |
|---|---|---|---|---|---|---|
| `order.completed` | The carrier confirms the parcel was delivered | `status` is `COMPLETED`, `completedAt` is set | No: `COMPLETED` is final | The recipient sends the parcel back: `order.returned` | Nothing | `orders/complete.go:188` |
