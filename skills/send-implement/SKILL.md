---
name: send-implement
description: Use after send-plan, to build an approved send-plan.md task by task. Use send-design first when there is no design.
---

# Send implement

Builds `send-plan.md`, task by task. Builds nothing the plan does not list.

Next skill: `send-verify`.

## Steps

1. Find `send-plan.md` with one search. None: stop and name `send-plan`.
2. Read the plan and its spec whole, then `AGENTS.md` and `CLAUDE.md`.
3. Run the task loop until no task has `Status: todo`.
4. Report: the files added and changed, each task's check with its result, and anything the plan lists that is not built.
5. Name `send-verify` as the next step and stop.

## Task loop

For each task with `Status: todo`, in plan order:

1. Tell the user: `Task <n> of <total>: <title>`.
2. Read the task's job card in `jobs/`, next to this file.
3. Create and modify exactly the files the task lists, with exactly its names. Read each pattern file first.
4. Run the task's check, and after a task that ran alone, its package-wide checks. A failure: fix it and run the check again. The same failure twice: set `Status: blocked: <the error>` in the plan, tell the user, and stop.
5. Have the task reviewed with `jobs/review.md`, a Document task with `jobs/describe-review.md`. Fix what it finds and run the check again.
6. Set `Status: done` in `send-plan.md`, before the next task starts.

| Tasks | Run by |
|---|---|
| Setup, Schema, Client, Keys, Application data change | You, in plan order |
| Document | One subagent per task, in one batch, right after Schema. Same `subagent_type` and prompt as Publish |
| Publish | One subagent per task, one batch at a time, in batch order. `subagent_type` is `general-purpose`, `prompt` is `Read <path of the job card> and do Task <n> of <path of send-plan.md>.` |
| Portal access, Page dependencies | One subagent per task, one at a time, with the same prompt |
| After a batch | You run the package-wide checks of each package the batch touched, then the batch's reviews, in one batch. Each failure goes back to its task's subagent |
| Pages | One subagent per task, in one batch, with the same prompt |
| Reviews | One subagent per finished task, a batch's reviews together. `subagent_type` is `explore`, `prompt` is `Read <path of the review card> and review Task <n> of <path of send-plan.md>.` |
| Gates | You, last |

## Setup

Task 1. Check each row yourself. For each row that is missing, in table order, ask the user for it, with the exact file and variable names.

| Needed | Check | When missing, the user |
|---|---|---|
| A signed-in CLI | `repost auth status` | Runs `repost auth login` |
| The plan's Repost environment | `repost send environments list` | Creates it in the dashboard under Send, or names an existing one |
| No catalog conflict | `repost send event-types list <env>` is empty, or is the catalog the spec extends | Chooses: extend it in the spec, replace it, or use another environment |
| `REPOST_SEND_API_KEY` and `REPOST_TOKEN` in the service's git-ignored env file | The file sets both names | Creates two tokens under the environment's Settings, API Tokens: one with the Publish scope, one with the Manage scope. Pastes them into the file you name |
| The application running, and the plan's account | The repository's docs | Starts it, or gives an account |

- No git-ignored env file: create one the service's configuration loader reads, and add it to `.gitignore`.
- The user tells you to build without a row: say which proofs `send-verify` will then not run.

## Rules

| Rule | |
|---|---|
| The plan is wrong about the code, or a task cannot be built as written | Stop. Ask one question. Change `send-design.md` and `send-plan.md` first, then the code |
| Names | Never invent an event, a field or a state: copy them from the plan. Name new code the way its pattern file does |
| Imports | Only from paths you have seen exist |
| Commands | Run in the foreground and wait. Never repeat a command that just succeeded. Never reread a file you just wrote |
| Servers and databases | Use them as they are. Never start, stop or restart a server. Never create, migrate, seed or reset a database. Ask the user |
| Keys | Never print a key's value. Never put one in a file git tracks |

## Never build

Repost stores, delivers, signs, retries and logs.

| Never | Instead |
|---|---|
| Outbox, events or webhooks table; a "webhook sent" column; a stored payload or delivery | Publish once the fact is final, with the plan's idempotency key |
| Queue, job type, worker, cron or sweeper for sending or retrying webhooks | Publish in the function the plan names |
| Anything in front of the generated client or the `repost` CLI: a wrapper, a facade, a class or function that mirrors the client, a script around a command | Call the client at the publish site and run the command as it is. Both work as shipped: the client validates and retries, and the idempotency key deduplicates |
| Tables, settings or screens for endpoints, subscriptions or signing secrets; signing code; a delivery log | Show the portal |
