---
name: send-design
description: Use first when a codebase needs to send webhooks to its customers with Repost Send, or when its events, recipients or webhook pages change.
---

# Send design

Produces one file the user approves: `send-design.md`. Writes no code and installs nothing.

Next skill: `send-plan`.

Do the five steps in order. The spec is names, tables and file paths, with no code.

## 1. Preflight

Read-only. At most 10 tool calls.

1. Read `AGENTS.md`, `CLAUDE.md` and `CONTRIBUTING.md`: the house rules and the folder for design documents.
2. Read the dependency manifests: language, framework, database, access layer, and every app with a user interface.
3. Search once for existing webhook work: `repost`, `webhook`, `outbox`.
4. Run `repost auth status`. Signed in: run `repost send environments list`, then `repost send event-types list <env>` for each.

What the preflight finds goes into the spec. The preflight ends with the question of step 2, asked in the same turn, as your first words to the user. Only when a row below is true does it come first:

| Found | Say |
|---|---|
| Not signed in to Repost | Ask them to run `repost auth login`, or to say there is no Repost organization yet |
| An outbound webhook system already in the codebase | Name it and ask whether Repost replaces it |
| A Repost environment that already has event types | Name it. Question 2 of the interview settles it |

## 2. Scope

Ask one question: what should this design cover?

| Option | Means |
|---|---|
| The whole product (Recommended) | Map every state change and propose events for all of it |
| One area | Offer two to four areas you saw, by name, such as Orders or Sales channels |
| The user's own list | They name the events and you map only those entities |

Skip it only when the request names the areas or the events to cover. A request for webhooks in general names none.

## 3. Explore

Read `rules.md` and `ui.md`, next to this file, before you start. They hold every fact about Repost this design needs.

Explore the chosen scope only. Each row is a job card in `jobs/`, next to this file.

| Round | Job card | Run | Returns |
|---|---|---|---|
| 1 | `jobs/state-map.md` | once | Stores; entities with their state fields |
| 1 | `jobs/recipients.md` | once | Recipients; roles |
| 1 | `jobs/side-effects.md` | once | What runs after a commit today, and where |
| 1 | `jobs/deploy-path.md` | once | Infrastructure code, secret store, CI, deployed stages, and the path one provider secret takes |
| 1 | `jobs/frontend.md` | once per app with a user interface | The app's stack, guards, navigation tree and package versions |
| 2 | `jobs/write-trace.md` | once per 8 entities that belong to a recipient and hold state | Every function that writes each entity |
| 3 | `jobs/facts.md` | once per entity with events, after question 2 | What each field and each event is, with its file and line |

- Before round 1, tell the user in one line what you are mapping.
- Run each job as a subagent: `subagent_type` is `explore`, `prompt` is `Read <path of the job card> and do that job. Scope: <scope>.` Add the app's directory for a frontend job. For round 2 add the entities, the write idiom and the data-access code the side-effects job named.
- One batch per round.
- Round 2 traces every entity the state map returned with an owner and a state field. Tell the user how many that is.
- Round 3 runs once the events are settled. Add the entity, its events with the function that commits each, and its proposed fields with their source columns.

Then build the map: one row per traced entity, each with one decision.

| Decision | When |
|---|---|
| Event | The recipient can see the entity in the app or its API, and the change is a business fact for them |
| Left out: bookkeeping | Sessions, audit logs, last-seen marks, drafts, rate limits, locks, cursors |
| Left out: internal machinery | Jobs, reconciliation, sync, provider-link state, and the steps of how the service fulfils the work: an internal transfer, a provider hop, a conversion |
| Left out: not theirs to know | Staff work, another party's data, a risk or compliance decision |
| Left out: no writer found | No code commits the change |
| Left out: measurement | A value that changes all the time; propose only the threshold it crosses |

Check: the map has as many rows as round 2 traced entities. In a row with events, every state value the recipient can see has its event, or the row says why it has none.

Show the user the map, summary first:

```text
State-change map
Scope       the whole product
Entities    84 in the schema, 52 belong to a recipient, 21 hold state
Proposed    27 events across 9 entities
Left out    12 entities: 7 internal machinery, 3 not theirs to know, 2 no writer found
```

| Entity | State changes | Written in | Proposed events, or why left out |
|---|---|---|---|
| `SalesChannel` | created; `status`: `PENDING` → `ACTIVE` → `CLOSED` | 4 functions in `channels/` | `salesChannel.created`, `salesChannel.activated`, `salesChannel.closed` |
| `CarrierBooking` | `status`: 6 values | 3 functions in `shipping/` | Left out: internal machinery |

## 4. Interview

Ask all nine, in order. Skip one only when the user's request already answers it: the repository never does.

Show what you propose in a message before each question, as a table or a tree. Then offer two to four options made of real names from the repository: a label and one sentence each.

| # | Topic | Ask |
|---|---|---|
| 1 | Recipients | Which parties receive webhooks, and the id column of each |
| 2 | Events | Changes to the map: rows to add, drop or move. An existing Repost catalog: extend it or replace it. Recommend the full proposed list |
| 3 | Payloads | Run round 3 first. Per entity: the fields you propose with what each is, and the sensitive ones you leave out. Then each `unknown` cell: the user fills it, or it stays out of the descriptions |
| 4 | UI build | Send message 1 of `ui.md`. Recommend the link to the hosted portal. Ask how the pages are built: the link, blocks, the app's own UI, or a mix per area |
| 5 | UI pages | Send message 2 of `ui.md`. Ask whether each app's areas and pages are right |
| 6 | UI place | Send message 3 of `ui.md`. Ask whether the places are right |
| 7 | Roles | Per app: who manages webhooks and who only views them, for their own party and for any party they act for. Say what a view-only user sees in the chosen build |
| 8 | Environments | The Repost environment for local development and for each deployed stage, and where each gets its two keys |
| 9 | Verification | Which proofs they want beyond automated tests: real deliveries in the development environment, of one event or of each main flow end to end; the pages opened in a browser, and with which account, named with the file that documents it |

## 5. Spec

1. Read `spec-template.md`, next to this file.
2. Present the spec in four messages and ask after each whether it is right: events, payloads and schema; publish sites; portal access and pages; deploy path, environments and verification. A decision a part raises gets its own question, after that one.
3. Every fact is copied from a facts row, with its evidence. Every event is named after its entity, and its payload model is that entity: `salesChannel.verified` belongs to `SalesChannel`. Every file and function in the publish sites part is copied from a write-trace row. Every route and navigation entry in the pages part is copied from a frontend job's tree.
4. Fix what the user corrects and show the fixed part again.
5. Save `send-design.md` in the repository's folder for design documents. With none: `docs/repost/send-design.md`. Same sections as the template, same order, every cell filled, "none" where there is nothing.
6. Give the user the path, name `send-plan` as the next step, and stop.
