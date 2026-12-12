# Job: frontend

Read-only. At most 15 tool calls. Return the four tables and the tree, and nothing else. Write "not found" where a search found nothing.

Input: the scope, and the directory of one app.

## Do

1. Read the app's manifest and the workspace's version catalog: the framework and its version. A React app: the React and Tailwind major versions, and the resolved versions of `@tanstack/react-table`, `recharts` and `react-day-picker`, with the count of the app's files that import each.
2. Read `components.json` if it exists: the directory its `ui` alias points to. Find the app's theme: the stylesheet that declares its color tokens, and where its pages import buttons, inputs and badges from.
3. Find who signs in to the app, and whether they act for their own party or for other parties.
4. Find how a page is limited to a role or permission: the guard, and one page that uses it.
5. Find how the app calls the backend: the client, and one call.
6. Map the navigation: the file that declares the main entries; the settings area with its sections and sub-pages; where the pages for integrating with the product live, such as API keys.
7. An app whose users act for other parties: find the page of each kind of party, and how it holds its tabs or sub-pages.
8. Find the Content-Security-Policy, if the app sets one.

## Return

| App | Path | Used by | Framework | React | Tailwind | `components.json`: `ui` alias | Theme tokens declared in | Primitives imported from | Content-Security-Policy set in |
|---|---|---|---|---|---|---|---|---|---|

| Package | Resolved version | Files in the app that import it |
|---|---|---|
| `@tanstack/react-table` | | |
| `recharts` | | |
| `react-day-picker` | | |

| Calls the backend through | One call (file) | Role or permission guard | One guarded page (file) |
|---|---|---|---|

| Party its users act for | That party's page (route) | Tabs or sub-pages declared in |
|---|---|---|

The navigation as a tree, with each entry's route and the file that declares it:

```text
<main entries>
Settings
  <section>
    <sub-page>    <route>
```
