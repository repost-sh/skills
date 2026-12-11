# Job: describe

Writes every description in one entity's schema files, from the spec's facts. Never opens the application's code.

Input: the task number and the path of `send-plan.md`. Run every `repost schema` command from the directory that holds `repost/`.

## Do

1. Read `descriptions.md`, beside `jobs/`.
2. Read the entity's rows in the spec: Events, Event facts and its payload table.
3. In the files the task lists, write the `///` of each catalog member, the `@description` of each `event`, the `///` of the `model`, the `@description` of each field and the `///` of each `enum`.
4. Run `repost schema fmt`, then `repost schema validate`: no errors, no warnings.

## Rules

| Rule | |
|---|---|
| Facts | Each sentence states a cell of the entity's fact rows. An `unknown` cell is left out |
| Declarations | Change no name, no type and no field. Only descriptions |
| Forms | The ones of `descriptions.md`, with its lengths |

## Return

The files you changed, the result of the check, and every `unknown` cell you left out.
