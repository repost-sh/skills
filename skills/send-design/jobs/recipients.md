# Job: recipients

Read-only. At most 15 tool calls. Return the three tables and nothing else. Write "not found" where a search found nothing.

Input: the scope.

## Do

1. Find the tables of the outside parties that could receive webhooks: customers, organizations, partners, merchants, tenants.
2. For each, find its stable public id column. Never an internal numeric id.
3. Find the roles: who may manage a party's settings, who may only view them, and where that is checked.
4. Find how an authenticated request identifies its party: the session or token field, and the function that reads it.

## Return

| Recipient | Table | Public id column | Form of the id |
|---|---|---|---|

| Role | May manage or only view | Checked in (file, function) |
|---|---|---|

| A request identifies its party through | File, function |
|---|---|
