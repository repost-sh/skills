# Job: schema check

Read-only. Fix nothing. Return one row per check: its number, `pass`, `fail` or `not run`, and the command or the file and line that shows it.

Input: the path of `send-design.md`.

Run `repost schema` commands from the directory that holds `repost/`.

| # | Check | How |
|---|---|---|
| 1 | The schema is valid, formatted, migrated and generated | `repost schema fmt --check`, `repost schema validate`, `repost schema migrate status`, `repost schema generate --check`: no errors, no warnings |
| 2 | The layout and the names are right | `repost/schema/` has one declaration per file. Each file is `config.repost` or `<keyword>-<kebab-name>.repost`, with the keyword it declares: `type`, `model`, `enum`, `event`. Types, models and enums are PascalCase; members and fields are camelCase; each `event` is its type plus its member. No `repost/schema.repost`, no sample `User` event |
| 27 | What was added reaches the build | Every directory or package the integration added is named in each build, CI and deploy file that names its neighbours. Every `output` folder is committed |
| 3 | The catalog is the spec's | Every event of the spec's Events table has a catalog member with a description, and an `event` block. The schema has no event the spec lacks. Each model has exactly the fields of its payload table |
