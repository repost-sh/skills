# Job: portal route

Builds the backend route that mints portal access, one per audience of the spec's Portal access table.

## Do

1. Read the pattern authenticated route of the row's audience.
2. Write the route the task names, like the pattern. It makes this request the way the service calls its other providers: its HTTP client, its timeout, its response validation.

```http
POST https://api.repost.sh/v1/customers/{customerId}/portal-access
Authorization: Bearer <REPOST_TOKEN>
Content-Type: application/json

{ "expiry": 3600, "readOnly": false }
```

3. Write a test: the route refuses an unauthenticated request, uses the customer its row names, and sets `readOnly` for a view-only role. A route for users who act for another party also refuses a signed-in user without that permission.
4. Run the task's check.

## Rules

| Rule | |
|---|---|
| Servers and databases | Use them as they are. Never start, stop or restart a server. Never create, migrate, seed or reset a database. When the task needs one changed, stop and report it |
| `customerId` | In the form of the spec's Recipients table, the same value the publish sites send for that party. Its source is the row's "customerId from". A user's own party: the signed-in session, never the request. Another party: the path, after the row's permission check |
| `readOnly` | `true` for the roles the spec lists as read-only |
| Response | `{ url, token }`, as Repost answered, and nothing else |
| Base URL | `REPOST_API_URL` when it is set |
| `REPOST_TOKEN` | An environment token with the `manage` scope. Server only |

## Return

The files you changed and the result of the task's check.
