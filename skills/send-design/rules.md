# Send design rules

## What Repost does

The application does one thing: it publishes an event for one customer. Repost does the rest. It stores the event, delivers it to every endpoint that customer registered, signs it, retries a failing delivery 11 times over up to two days, dead-letters what still fails, replays it on request, and gives each customer a portal for their endpoints and delivery logs.

So a design holds four things: the events, where each is published, a backend route that mints portal access, and the pages that show the portal.

## Never design

| Never | Repost already | Design instead |
|---|---|---|
| Outbox, events or webhooks table; stored payloads or deliveries; a "webhook sent" column | Stores every message and attempt | A publish once the fact is final, with an idempotency key |
| Queue, job type, worker, cron or sweeper for sending or retrying | Retries, dead-letters, replays | One publish call as the last step of the business operation |
| Tables, settings or screens for endpoints, subscriptions or signing secrets | Gives each customer a portal | The portal |
| Signing code, retry or backoff loop, delivery log | Signs, retries, logs | Nothing |
| Anything in front of the generated client: a wrapper, a facade, a class or function that mirrors its methods | Generates a typed client with one method per event, which validates, retries and times out | A direct call at the publish site |

An older webhook system already in the codebase: name it in the spec and ask the user whether Repost replaces it.

## Names

These are Repost's names: the schema, the events on the wire, the keys. Every name in the application's own code is the repository's.

| Thing | Form | Example |
|---|---|---|
| Entity | The name the application's API and pages give it: singular, PascalCase. A model named for storage (`InvoiceRecord`) takes that public name: `Invoice` | `SalesChannel` |
| Fact | camelCase, past tense, what the recipient now has. A status named for the service's own work (`ISSUED`, `DISPATCHED`, `ALLOCATING`) is renamed: a shipping label that now exists is `created` | `created`, `verified`, `closed` |
| Event | Entity in camelCase, a dot, the fact | `salesChannel.verified` |
| Payload model | The entity's name. One per entity, shared by its events | `SalesChannel` |
| Payload field | camelCase. An id ends in `Id`, a timestamp in `At`. Optional (`Type?`) exactly when its source column can be null | `customerId`, `verifiedAt` |
| Enum | Entity plus field, PascalCase | `SalesChannelStatus` |
| Enum value | Exactly as the application's API returns it | `PENDING_REVIEW` |
| `customerId` | The recipient's stable public id. Prefixed per kind when two kinds could collide. The same value wherever that party is named: at every publish and at portal access | `mkt_8f2k`, `sel_41xa` |
| Idempotency key | `<event>:<entity public id>:<customerId>`. An event that repeats adds `:<occurrence value>`. Repost remembers a key for 10 minutes: it covers the retries of one publish, so each fact is published once, by the operation that commits it | `salesChannel.verified:sc_77:sel_41xa`, `salesChannel.disabled:sc_77:sel_41xa:log_9c2` |
| Keys | `REPOST_SEND_API_KEY` publishes. `REPOST_TOKEN` mints portal access | |

## Rules

| Topic | Rule |
|---|---|
| Event | One committed business fact a recipient acts on, never a step of how the service fulfils the work. Each distinct change is its own event: `purchaseOrder.submitted`, `purchaseOrder.approved`, never `purchaseOrder.updated` |
| Event | Lists every function of the map that commits its change. A state no code commits gets no event |
| Event | Unless the user asks: no event per table write, none that relays another provider's webhook |
| Payload | The entity's public state after the change: public id, status, amounts, timestamps, public ids of related objects |
| Amount | A `String` holding the decimal as stored, or an `Int` in minor units, next to its currency. Never a `Float` |
| Privacy | Never in a payload: a person's name, email, phone, address, date of birth, document or tax number; a bank account or card number; text a person typed (titles, notes, memos, references); credentials or tokens; risk or compliance fields; internal numeric ids; another provider's raw payload |
| Descriptions | Public: shown on the event docs site, in the portal and in the generated clients. Written at build time, only from the spec's fact tables. A fact has its file and line. With none, the cell says `unknown`. Never from a name alone, and nothing internal |
| Recipient | One Repost customer per receiving party. One publish reaches one customer. An event several parties receive is published once for each, with the same payload, which carries the public id of the party the entity belongs to |
| Publish when | As the last step of the business operation, once the fact is final: every transaction is committed and every step that could still undo it has succeeded. Never inside a transaction, never in a pre-commit hook |
| Publish when | A best-effort step that fails (an email, a receipt, a realtime push) does not hold the publish back |
| Publish where | In the business operation that owns the change, where the codebase already runs what follows a commit. Never in data-access code: a repository, a DAO, a model, an ORM hook. A write through data-access code or a shared helper is published by each business function that calls it |
| Publish how | One call to the generated client, as generated, at the publish site |
| Failed publish | Where the codebase already retries that step: the publish fails the step. Elsewhere: the error is logged and the business operation succeeds. A publish a user waits on gets a shorter limit through the client's own timeout option |
| Repeat | An event repeats when its entity can enter the state more than once: a toggle, a suspension, a correction request, a failure. Its key then ends with a value read from committed data that is the same for one occurrence and differs for the next. The data has none: ask the user. Never a random value, never the clock |
| Schema home | One `repost/` directory per event catalog, in the repository that publishes. One service publishes: beside its manifest. Several do: they share it, with one `generator` block per client |
| Portal access | One authenticated backend route per audience that opens the portal. A user acting for their own party: the customer id comes from the session, never from the request. A user acting for another party, such as staff: it comes from the route's path, behind the codebase's permission check for that. View-only roles get `readOnly: true`. The route returns the `url` and `token` Repost answers, and nothing else |
| Keys | Two per environment. Local: a git-ignored env file. Deployed: through the codebase's own infrastructure code and secret store, in every file of the secret path the deploy-path job returned. Never a value in a committed file, never a second way to carry a secret |
| Credentials | Name an account and the file that documents it. A password, a code or a key never appears in a message or in the spec |

## Generated client

`repost schema generate` writes the client in the service's language. `repost schema languages --json` lists what each language requires.

| Language | Generated | In git |
|---|---|---|
| Go, Python | Into the `output` folder its `generator` block names | Yes |
| Java, Kotlin | In every build, by the Maven or Gradle plugin | No |
| C# | Into `output`; or in the build, by the MSBuild package | An `output` folder: yes |
| TypeScript | Into `output`; with none, into `node_modules`, where every fresh install runs `repost schema generate` again | An `output` folder: yes |

- Where a language has two ways, propose the committed `output` folder: no install or build then needs the CLI.
- Another language publishes over HTTP, with no generated client.
- The schema directory and each generator's options are part one of the spec, for the user to approve.
