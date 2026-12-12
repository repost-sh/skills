# Job: page

Builds the webhook pages of one app: one page per row of that app in the spec's UI table.

## Do

1. Make the spec's dependency upgrades first, where the workspace declares its versions. Run the workspace's package-wide checks before going on.
2. Read the pattern settings page.
3. Build each page at its route, with its navigation entry, like the pattern: its router, layout, data fetching, access control, loading and error components.
4. Render exactly the block or frame the row names. It cannot be built in this app: stop and report it.
5. Give every page a function that fetches a fresh token from the portal access route of the row's audience.
6. Run the task's check.

The pages look like the rest of the app. They use the app's own primitives and the color tokens of the spec's Theme line. Where an install adds a color the app's theme lacks, set it from the app's palette; where it would replace a primitive the app already has, keep the app's. No default color of the registry stays.

Use servers and databases as they are. Never start, stop or restart a server. Never create, migrate, seed or reset a database. When the task needs one changed, stop and report it.

## Frame

Install `@repost/portal-react`.

```tsx
import { RepostPortal } from "@repost/portal-react";

<div style={{ height: "100vh" }}>
  <RepostPortal url={portalUrl} getPortalToken={getPortalToken} surface="endpoints" />
</div>
```

| Prop | Value |
|---|---|
| `url` | The `url` from one call to the portal access route |
| `getPortalToken` | Returns the `token` from a new call |
| `surface` | The row's: `"endpoints"`, `"event-catalog"`, `"logs"`, `"dead-letter-queue"`. Area "all": leave it out |

- One page per area: pass `onNavigationIntent`, and navigate there to the route of `intent.surface` with the app's own router. The frame blocks a link that leaves its area and reports it there.
- Height goes on a wrapper element. `<RepostPortal>` fills its parent; a height class on it loses to its own inline `height: 100%`.
- An app with a Content-Security-Policy: allow `https://portal.repost.sh` in `frame-src`.
- Not React: install `@repost/portal-js`.

```ts
import { createPortalEmbed } from "@repost/portal-js";

const embed = createPortalEmbed({ url: portalUrl, getPortalToken, surface: "endpoints" });
embed.mount(container);
```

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
