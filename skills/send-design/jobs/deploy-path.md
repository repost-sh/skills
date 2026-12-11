# Job: deploy path

Read-only. At most 20 tool calls. Return the tables and nothing else. Write "not found" where a search found nothing.

Input: the scope.

## Do

1. Find what the codebase uses for each row of the first table: the tool and the directory or file that holds it.
2. List the deployed stages of the service, and what deploys each.
3. Take one secret of a provider the service already calls. Follow it from where its value is stored to where the service reads it. List every file that names it, in order.

## Return

| Kind | Tool | Where |
|---|---|---|
| Infrastructure code | | |
| Secret store | | |
| CI | | |
| Container or build image | | |
| Local environment | | |

| Stage | Deployed by |
|---|---|

| Path of `<SECRET_NAME>` | File and line | What the file does with it |
|---|---|---|
| 1 | | Stores, declares, syncs, injects, validates or documents it |
