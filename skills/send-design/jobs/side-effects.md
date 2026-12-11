# Job: side effects

Read-only. At most 20 tool calls. Return the four tables and nothing else. Write "not found" where a search found nothing.

Input: the scope.

## Do

1. Read three business operations in scope that commit a state change. List what each does after its commit: notification, email, audit entry, call to another provider, job.
2. For each mechanism, find where that code runs (inline after the transaction, after-commit hook, event bus, job) and whether a failure is retried.
3. Name the directories or files where that code lives. When the codebase keeps its data-access code apart (repositories, DAOs, models), name where, and whether any of it runs there.
4. Find where the service creates its long-lived clients: its database client, its clients of other providers.
5. Search for outbound webhook or Repost work already there: a `repost/` directory, a Repost package in a manifest, webhook tables, webhook senders.

## Return

| Mechanism | Runs | Retried on failure | Example (file, function) |
|---|---|---|---|

| What follows a commit runs in | Data access kept in | Side effects there today |
|---|---|---|

| Long-lived clients created in |
|---|

| Existing webhook or Repost work | Path |
|---|---|
