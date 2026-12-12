---
name: send-plan
description: Use after send-design, when an approved send-design.md needs its implementation plan, send-plan.md.
---

# Send plan

Turns the approved `send-design.md` into `send-plan.md`: ordered tasks, each with its exact files, its exact names and one check. Writes no code.

Next skill: `send-implement`.

## Steps

1. Find `send-design.md` with one search. None: stop and name `send-design`.
2. Read it whole. A gap or a contradiction: ask the user one question, correct the spec, then go on.
3. Find a pattern for each file the plan creates, and the repository's commands. At most 15 tool calls.
4. Write `send-plan.md` beside the spec, from the template: the tasks in the fixed order, every file as a full path.
5. Check the plan against the check table. Fix what fails.
6. Show the user the task titles and ask for approval. Then name `send-implement` as the next step and stop.

## Patterns

Every file a task creates names one existing file of the same kind: a route, a page with its navigation entry, a test, a place where the service creates a client. The build copies that file's structure, naming and error handling.

## Commands

From the manifests and the repository's instructions, per package the plan touches: format, lint, test, and the check that the whole package compiles or typechecks. "none" where the repository has none.

## Names

Schema names have one form each:

| In the spec | Declaration | File in `repost/schema/` |
|---|---|---|
| Entity `SalesChannel` | `type SalesChannel`, `model SalesChannel` | `type-sales-channel.repost`, `model-sales-channel.repost` |
| Event `salesChannel.verified` | Member `verified` of `type SalesChannel`, and `event SalesChannelVerified` | `event-sales-channel-verified.repost` |
| Enum `SalesChannelStatus` | `enum SalesChannelStatus` | `enum-sales-channel-status.repost` |
| Each generator | `generator <name>` | `config.repost` |

- One declaration per file. The file is the keyword, a hyphen, and the declaration's name in kebab-case.
- The directory and each generator's options are the spec's Schema row.
- The two keys are `REPOST_SEND_API_KEY` and `REPOST_TOKEN`.
- Every other name is the repository's: a new file, function or variable is named the way its pattern's neighbours are.

## Task order

| # | Task | Job card | One task per |
|---|---|---|---|
| 1 | Setup | none | plan |
| 2 | Schema | `schema` | plan |
| then | Document `<Entity>` | `describe` | entity |
| then | Client | `client` | plan |
| then | Keys | `keys` | plan |
| then | Application data change | none | plan, only when the spec changes the application's own data model |
| then | Publish `<Entity>` | `publish` | entity |
| then | Portal access | `portal-route` | plan |
| then | Page dependencies | `page` | plan, only when the spec's UI names an upgrade or a block |
| then | Pages `<app>` | `page` | app |
| last | Gates | none | plan |

- Document, publish and page tasks run in batches. Every other task runs alone.
- Give each publish task a `Batch` number: tasks that modify no common file share a batch. A file several of them would add to is written once, by an earlier task.
- A publish task holds everything its builder needs, copied from the spec: each event's recipients and idempotency key, and the payload's fields with their source columns.
- A task's check is its own tests. The package-wide checks run after each batch and after each task that runs alone.
- Page dependencies holds each dependency upgrade of the spec with the code it breaks, the registry entry, and every block installed once into the directory the spec names. The page tasks add only pages and navigation.
- Application data change holds each change the spec makes to the application's own data model, written for review the way the codebase's last one is. No task applies it: the task ends by asking the user to apply it.

## Checks

| Check | Rule |
|---|---|
| Coverage | Every event has its schema files, a publish task and a test. Every entity has its Document task. Every row of the spec's publish sites is in a publish task. Every Portal access row has its route in the portal access task. Every UI row is in a page task. Every chosen proof is in the Gates task |
| Names | Every schema name has its form. Every other name follows its pattern |
| Concrete | Every file is a full path. Every created file names its pattern file. No "TBD", no "similar to", no "as needed" |
| One owner | No file is modified by two tasks of one batch |
| Green | Every task's check runs only its own tests. No task's check runs a whole suite |
| Last step | Every publish site is a business function, and the publish is its last step. None is in the data-access code the spec names |
| Direct | Every publish is a call to the generated client. No task creates code that stands in front of it |
| Reaches the build | Every directory or package the plan creates is added to each build, CI and deploy file that lists its neighbours |

## Template

````markdown
# Send plan

Spec: `<path of send-design.md>`
Service: `<service directory>`, <language>, <package manager>

## Commands

| Package | Format | Compiles or typechecks | Lint | Test |
|---|---|---|---|---|

## Tasks

### Task 1: Setup

Status: todo

- A signed-in CLI: `repost auth status`
- The environment `<name>`: `repost send environments list`
- No catalog conflict: `repost send event-types list <name>`
- `REPOST_SEND_API_KEY` and `REPOST_TOKEN` in `<git-ignored env file>`
- The application running, and the account `<account>`

### Task 2: Schema

Status: todo
Job card: schema

Create:
- `<schema directory>/config.repost`: `generator <name>`, with the options of the spec's Schema row
- `<schema directory>/type-order.repost`: `type Order`, members `completed`, `cancelled`
- `<schema directory>/model-order.repost`: `model Order`, the fields of the spec's payload table
- `<schema directory>/enum-order-status.repost`: `enum OrderStatus`
- `<schema directory>/event-order-completed.repost`: `event OrderCompleted`
- `<schema directory>/event-order-cancelled.repost`: `event OrderCancelled`

Check: `repost schema fmt`, then `repost schema validate`: no errors, no warnings

### Task 3: Document Order

Status: todo
Job card: describe

Modify:
- `<schema directory>/type-order.repost`, `model-order.repost`, `enum-order-status.repost`, `event-order-completed.repost`, `event-order-cancelled.repost`: every description, from the spec's fact rows of `Order`

Check: `repost schema fmt`, then `repost schema validate`: no errors, no warnings

### Task 7: Publish Order

Status: todo
Job card: publish
Batch: 1

Events: `order.completed`, `order.cancelled`. Published to: <recipients>. Key: `<event>:<order id>:<customerId>`
Payload: `id` from `<column>`, `status` from `<column>`, `completedAt` from `<column>` (optional)

Modify:
- `<path>`, `complete`: publish `order.completed` as the last step, after `notifyOrderCompleted`. Failure: logged
- `<path>`: the test of that publish (pattern: `<file>`)

Check: `<the command that runs those tests>` passes

### Task <last>: Gates

Status: todo

Check: `<format>`, `repost schema fmt --check`, `repost schema validate`, `repost schema migrate status`, `repost schema generate --check`, `<compiles or typechecks>`, `<lint>`, `<test>`: all pass

Proofs for `send-verify`: <the spec's chosen proofs>
````
