# Send UI

What Repost ships for webhook pages. Take these facts from this file: never look them up on npm, in the registry or on the web.

## Areas

Each recipient manages its webhooks in four areas.

| Area | The recipient can |
|---|---|
| Endpoints | Add, edit, pause, resume and delete endpoints; choose the event types each one receives; see its signing secret |
| Event catalog | Read every event type with its fields and a sample payload; send a test event |
| Delivery logs | Follow deliveries live, search them, open one to see every attempt, replay it |
| Dead-letter queue | See the deliveries that failed every retry, and replay them |

## Ways to build a page

| Way | What it is | Looks like | Works in |
|---|---|---|---|
| Block | A finished view. `npx shadcn@latest add @repost/<name>` copies its source into the app from the shadcn registry `https://repost.sh/r/{style}/{name}.json` | The app: its own theme, and source the app owns | React with Tailwind v4 and shadcn (`components.json`) |
| Frame | The hosted portal in an iframe: `<RepostPortal>` from the npm package `@repost/portal-react`, or `@repost/portal-js` outside React. With `surface`: one area, without the portal's header and tabs | Repost's portal, in the colors of the environment's theme | Every app |
| Own UI | The app's own screens on the hooks of `@repost/portal-react`: `useEndpoints`, `useLogsFeed`, `useDlq` and the rest | Whatever the app builds | React. The app builds and maintains every table, form and empty state |

A block is a registry item, not an npm package: `npm view @repost/endpoint-management` finds nothing, and that is expected.

## Block or frame, per area

| Area | Block | The block also needs | Only the frame has |
|---|---|---|---|
| Endpoints | `@repost/endpoint-management` | nothing | Custom headers, signing-secret rotation, held deliveries, a page per endpoint |
| Event catalog | `@repost/event-catalog` | nothing | Generated types in 27 languages, a test sent to a one-time URL |
| Delivery logs | `@repost/webhook-dashboard` | `@tanstack/react-table` 9, `recharts` 3, `react-day-picker` 9 | Bulk replay |
| Dead-letter queue | `@repost/webhook-dlq` | `@tanstack/react-table` 9 | Recovery of a whole endpoint at once |

- Every block installs `@repost/portal-react`, `radix-ui`, `lucide-react` and `class-variance-authority`, and the registry's primitives (`button`, `badge`, `input` and others) into the directory of the app's `ui` alias.
- Frame `surface` values: `endpoints`, `event-catalog`, `logs`, `dead-letter-queue`. Without `surface`, one page shows the whole portal with its own header and tabs: area "all".

## View-only users

| Way | A user with read-only access |
|---|---|
| Frame | Sees no write control |
| Block | Sees the write controls. Repost refuses the write |
| Own UI | Sees what the app renders |

## Recommend

| Situation | Recommend |
|---|---|
| The app takes blocks | Blocks for all four areas |
| A block needs a package version the app pins lower | Name the package, both versions and how many of the app's files import it. Offer the upgrade, or the frame `surface` for that area |
| The app is not React with Tailwind v4 and shadcn | The frame, one `surface` per page |
| View-only users must see no write control | The frame for the areas they open |
| The recipient needs something only the frame has | The frame for that area |

## Pages and places

The user decides both, in questions 5 and 6. Propose them from the app's own navigation tree: pages split the way their neighbours are, placed beside the pages the same reader already uses to integrate with the product.

## Three messages

Send each message before its question. Fill every `<...>` from the frontend jobs.

Message 1, before question 4. Then the "Block or frame, per area" table as it stands above.

```text
Webhook pages: how to build them
<app>   <framework>, Tailwind <major>, shadcn <yes or no>: blocks <install | do not install>
        <package> <version> -> <needed>, imported by <count> files   (one line per package below what a block needs)
```

Message 2, before question 5.

| App | Used by | Manages the webhooks of | Areas | Pages |
|---|---|---|---|---|
| `<app>` | <who signs in> | <their own party, or the parties they act for> | <the four, or fewer> | <count> |

Message 3, before question 6. One tree per app: the neighbours that exist, and `+` on every new entry with its route.

```text
<app>
  Settings
    Developers
      API keys             /settings/developers/api-keys
      + Webhooks
        + Endpoints          /settings/developers/webhooks/endpoints
        + Event catalog      /settings/developers/webhooks/event-catalog
        + Delivery logs      /settings/developers/webhooks/logs
        + Dead-letter queue  /settings/developers/webhooks/dead-letter-queue
```
