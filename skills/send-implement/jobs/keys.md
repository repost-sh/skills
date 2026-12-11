# Job: keys

Declares the two Repost keys along the spec's Deploy path.

## Do

1. In every file of the spec's Deploy path, declare `REPOST_SEND_API_KEY` and `REPOST_TOKEN` the way its example secret is declared there. Add no file, tool or mechanism the path does not have.
2. Report every deployed stage that still needs a value for either key.

## Rules

| Rule | |
|---|---|
| `REPOST_SEND_API_KEY` | Publishes. The generated client reads it from the environment |
| `REPOST_TOKEN` | Mints portal access, with the `manage` scope. The portal access route reads it |
| Server only | Neither appears in frontend code, or in a variable the frontend build exposes to the browser |
| Values | Never printed. Never in a file git tracks |

## Check

The package-wide checks pass.
