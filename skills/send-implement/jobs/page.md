# Job: page

Builds the webhook pages of one app: one page per row of that app in the spec's UI table.

## Do

1. Make the spec's dependency upgrades first, where the workspace declares its versions. Run the workspace's package-wide checks before going on.
2. Read the pattern settings page.
3. Build each page at its route, with its navigation entry, like the pattern: its router, layout, data fetching, access control, loading and error components.
4. Render exactly the block, own UI or link the row names. It cannot be built in this app: stop and report it.
5. Give every page a function that fetches a fresh token from the portal access route of the row's audience.
6. Run the task's check.

The pages look like the rest of the app. They use the app's own primitives and the color tokens of the spec's Theme line. Where an install adds a color the app's theme lacks, set it from the app's palette; where it would replace a primitive the app already has, keep the app's. No default color of the registry stays.

Use servers and databases as they are. Never start, stop or restart a server. Never create, migrate, seed or reset a database. When the task needs one changed, stop and report it.

## Link

A button on the row's page, made of the app's own button: on each click, it calls the portal access route of the row's audience and opens the `url` it returns.

- Call the route on every click. A link opens once: another browser gets "Session expired".
- Never keep the `url` in the page or the app's state.

## Own UI

React: install `@repost/portal-react`.

```tsx
import { RepostPortalProvider } from "@repost/portal-react";

<RepostPortalProvider getToken={getToken}>
  <EndpointsPage />
</RepostPortalProvider>
```

- The hooks run inside `RepostPortalProvider`: `useEndpoints`, `useLogsFeed`, `useDlq` and the rest. Each mutation has its hook, such as `useRotateEndpointSecret`.
- A read-only row: hide every write control while `usePortalContext().data?.readOnly` is `true`.
- Not React: install `@repost/portal-js`, create one client with `createPortalClient({ getToken })`, and port the source of the area's block from `https://repost.sh/r/{style}/{name}.json` to the app's framework.

## Blocks

1. Add `"@repost": "https://repost.sh/r/{style}/{name}.json"` to `registries` in the app's `components.json`.
2. Run `npx shadcn@latest add` with only the blocks the rows name.

| Block | Use |
|---|---|
| `@repost/endpoint-management` | `<EndpointManagement getToken={getToken} />` |
| `@repost/event-catalog` | `<EventCatalog getToken={getToken} />` |
| `@repost/webhook-dashboard` | `<WebhookDashboard getToken={getToken} className="h-[720px]" />` |
| `@repost/webhook-dlq` | `<WebhookDlq getToken={getToken} />` |

Import each from the file the command wrote.

## Return

The files you changed and the result of the task's check.
