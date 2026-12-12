# Job: browser

Opens every webhook page as a signed-in user, with your browser tool. No browser tool: record checks 21 to 23 and 26 as `not run` and say so.

## Before

| Needed | Check |
|---|---|
| The applications running | Their URLs answer. Not running: ask the user. Never start them yourself |
| The account the spec names | Sign in with it. A page blocked by onboarding or a missing permission: ask the user, never stub around it |

## Checks

For each row of the spec's UI table:

| # | Check | How |
|---|---|---|
| 21 | The page opens | Reach it through its navigation entry, as a role of "Shown to". It shows the row's area, not an error or an empty frame |
| 22 | It fills its space and looks like the app | The area has the height of the page's content region, not a collapsed strip. Its buttons, inputs and accents have the colors of the app's own pages. The browser console shows no error from the page |
| 23 | Roles hold | A read-only role sees no control that creates, edits or deletes. A role outside "Shown to" cannot reach the page |
| 26 | The catalog reads well | Once the schema is deployed: on an event catalog page, open one event of three entities. Each shows its description and a description on every field |

## Return

One row per page and check: `pass`, `fail` or `not run`, with a screenshot path or the text you saw.
