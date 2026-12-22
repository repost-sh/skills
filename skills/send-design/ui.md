# Send UI

What Repost ships for webhook pages. Take these facts from this file: never look them up on npm, in the registry or on the web.

## Areas

Each recipient manages its webhooks in four areas.

| Area | The recipient can |
|---|---|
| Endpoints | Add, edit, pause, resume and delete endpoints; choose the event types each one receives; see its signing secret |
| Documentation | Read every event type with its fields and a sample payload; send a test event |
| Delivery logs | Follow deliveries live, search them, open one to see every attempt, replay it |
| Dead-letter queue | See the deliveries that failed every retry, and replay them |

## Ways to build a page

| Way | What it is | Looks like | Works in |
|---|---|---|---|
| Link | A Webhooks entry in the app's navigation that opens the hosted portal: it calls the portal access route and opens the `url` it returns. The whole portal, with its own sidebar: a switcher over the recipient's destinations (its word for endpoints), each with Overview, Test events, Logs, Failed deliveries and Settings, then Documentation | Repost's portal, with the organization's branding: logo, product name, colors | Every app. Nothing to build or maintain beyond the button and the route |
| Block | A finished view. `npx shadcn@latest add @repost/<name>` copies its source into the app from the shadcn registry `https://repost.sh/r/{style}/{name}.json` | The app: its own theme, and source the app owns | React with Tailwind v4 and shadcn (`components.json`) |
| Own UI | The app's own screens on the hooks of `@repost/portal-react`: `useEndpoints`, `useLogsFeed`, `useDlq` and the rest. Outside React, on the client of the npm package `@repost/portal-js`, porting a block's source from the registry | Whatever the app builds | Every app. The app builds and maintains every table, form and empty state |

A block is a registry item, not an npm package: `npm view @repost/endpoint-management` finds nothing, and that is expected.

## Block or link, per area

| Area | Block | The block also needs | Only the hosted portal has |
|---|---|---|---|
| Endpoints | `@repost/endpoint-management` | nothing | Custom headers, signing-secret rotation, a page per endpoint |
| Documentation | `@repost/event-catalog` | nothing | Generated types in 27 languages, a test sent to a one-time URL |
| Delivery logs | `@repost/webhook-dashboard` | `@tanstack/react-table` 9, `recharts` 3, `react-day-picker` 9 | Bulk replay |
| Dead-letter queue | `@repost/webhook-dlq` | `@tanstack/react-table` 9 | Recovery of a whole endpoint at once |

- Every block installs `@repost/portal-react`, `radix-ui`, `lucide-react` and `class-variance-authority`, and the registry's primitives (`button`, `badge`, `input` and others) into the directory of the app's `ui` alias.

## View-only users

| Way | A user with read-only access |
|---|---|
| Link | Sees no write control |
| Block | Sees the write controls. Repost refuses the write |
| Own UI | Sees what the app renders. `usePortalContext` tells it the session is read-only |

## Recommend

| Situation | Recommend |
|---|---|
| Default | The link: one Webhooks entry that opens the hosted portal, for all four areas. It is the whole portal, always current, in the organization's branding |
| The user wants the pages inside the app, and the app takes blocks | Blocks for the areas they want inside; the link for the rest |
| A block needs a package version the app pins lower | Name the package, both versions and how many of the app's files import it. Offer the upgrade, own UI for that area, or the link |
| The user wants the pages inside the app, and the app is not React with Tailwind v4 and shadcn | Own UI, one page per area, or the link |
| View-only users must see no write control | The link, or own UI that hides it for them |
| A block or own UI lacks something only the hosted portal has | The link beside that area's page |

## Pages and places

The user decides both, in questions 5 and 6. Propose them from the app's own navigation tree: pages split the way their neighbours are, placed beside the pages the same reader already uses to integrate with the product.

## Three messages

Send each message before its question. Fill every `<...>` from the frontend jobs.

Message 1, before question 4: recommend the link. Then the "Block or link, per area" table as it stands above, for a user who wants pages inside the app.

```text
Webhook pages: how to build them
<app>   <framework>, Tailwind <major>, shadcn <yes or no>: blocks <install | do not install>
        <package> <version> -> <needed>, imported by <count> files   (one line per package below what a block needs)
```

Message 2, before question 5.

| App | Used by | Manages the webhooks of | Areas | Pages |
|---|---|---|---|---|
| `<app>` | <who signs in> | <their own party, or the parties they act for> | <the four, or fewer> | <count> |

Message 3, before question 6. One tree per app: the neighbours that exist, and `+` on every new entry with its route. With the link, one entry opens the portal; with blocks or own UI, one entry per page.

```text
<app>
  Settings
    Developers
      API keys             /settings/developers/api-keys
      + Webhooks           opens the hosted portal
```

```text
<app>
  Settings
    Developers
      API keys             /settings/developers/api-keys
      + Webhooks
        + Endpoints          /settings/developers/webhooks/endpoints
        + Logs               /settings/developers/webhooks/logs
        + Dead letter queue  /settings/developers/webhooks/dead-letter-queue
        + Documentation      /settings/developers/webhooks/documentation
```
