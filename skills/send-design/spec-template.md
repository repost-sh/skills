# Send design

## Summary

```text
Scope        <the whole product | the areas | the user's list>
Recipients   <each recipient and the form of its customerId>
Events       <count> across <count> entities
  <entity>   <its facts, comma separated>
Left out     <count> entities: <count per reason>
Publishing   last step of <count> business operations
Portal       <count> access routes, <count> pages in <apps>
Not built    no outbox, queue, worker or webhook tables: Repost stores, retries and delivers
```

## Persistence

| Store | Access layer | Schema declared in | Write idiom | Writes confined to |
|---|---|---|---|---|

## Recipients

| Recipient | Table | customerId | Example |
|---|---|---|---|

## State changes

One row per traced entity, proposed or left out.

| Entity | State changes | Written in (file, function) | Decision |
|---|---|---|---|

## Events

| Event | State change | Payload model | Published to | Repeats | Idempotency key |
|---|---|---|---|---|---|

## Event facts

| Event | Happens when | True in the payload then | Can repeat | Not this event when | Followed by | Evidence |
|---|---|---|---|---|---|---|

## Payload models

### <Entity>

| Field | Type | Source column | Is | Format | Set when, null when | Evidence |
|---|---|---|---|---|---|---|

Left out: <columns, and why>

## Schema

| Schema directory | Generator | Options | Generated client | In git |
|---|---|---|---|---|
| `<directory>/repost/schema/` | `<name>`, `<language>` | <each option the language requires, with its value> | <the `output` folder, the build plugin, or the default> | <yes or no> |

## Publish sites

```text
<trigger> -> <business operation> -> commit -> <its other steps> -> Repost client -> Repost -> the recipient's endpoints
```

- Service directory:
- Language and package manager:
- After-commit mechanism: <the codebase's own, with one function that uses it today; or "inline after the commit">
- What follows a commit runs in: <directories or files>
- Data access, never a publish site: <directories, or "not separate">
- Client options: <the defaults, or each option with its value and why>

| File, function | Commits | Publishes | Last step, after | Failure |
|---|---|---|---|---|
| `<file>`, `complete` | `Order.status` → `COMPLETED` | `order.completed` | `notifyOrderCompleted` | Logged |

## Portal access

One row per audience that opens the portal.

| Audience | Route | customerId from | Read-only for |
|---|---|---|---|

## UI

| App | Area | Route | Navigation entry | Block or frame `surface` | Audience | Shown to |
|---|---|---|---|---|---|---|

Dependency upgrades: <package, from, to; or none>

Theme: <per app, the stylesheet that declares its color tokens, and where its pages import primitives from>

## Deploy path

| Kind | Tool | Where |
|---|---|---|
| Infrastructure code | | |
| Secret store | | |
| CI | | |
| Container or build image | | |
| Local environment | | |

The two keys travel as `<SECRET_NAME>` does:

| Path | File and line | What the file does with it |
|---|---|---|

## Environments

| Stage | Repost environment | Existing catalog: extended, replaced or none | Where `REPOST_SEND_API_KEY` and `REPOST_TOKEN` come from |
|---|---|---|---|

## Verification

| Proof | Chosen | With |
|---|---|---|
| Automated tests | yes | <test command> |
| Real deliveries | <no, one event, or the flows by name> | <development environment> |
| Pages in a browser | <yes or no> | <each account, and the file that documents it> |

## How to trigger each event locally

| Event | Steps |
|---|---|
