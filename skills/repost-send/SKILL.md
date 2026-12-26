---
name: repost-send
description: Author, format, validate, generate, migrate and deploy Repost `.repost` webhook schemas — the language, every compiler rule, and the mandatory fmt→validate→generate loop.
---

# repost-send

Everything you need to work on a Repost **Send** webhook schema, shipped inside
the binary. The `.repost` grammar, semantics, compiler rules and migration rules
in this file are the **only** source you may use for them. Never consult
`web_search`, never consult external documentation, and never infer a rule from
Prisma, GraphQL, JSON Schema or Svix — the language is a fork and it diverges.
If something you need is not covered here, say **"not covered by the repost-send
skill"** and stop.

This skill does **not** tell you *which* events a product should have, how to
name a domain, how granular to make an event, or how to version a catalog. It
tells you how to *express* a design that the user has already decided. If the
user asks you to design their event model, say so and ask them for the design.

---

## 1. What Send is

Repost **Send** is outbound webhooks. A user declares an **event catalog** in
`.repost` files, and the platform gives them:

- **Event types** — stable dotted wire names (`book.created`) with a JSON Schema
  per event, published to the user's subscribers.
- **Versions and migrations** — a `repost/migrations/<timestamp>_<name>/`
  directory per change, committed to git, with lineage and checksums. The
  deployed environment tracks the same lineage.
- **Deployed environments** — each environment (development, staging,
  production, …) holds a deployed schema. `migrate deploy` applies committed
  migrations; `push` overwrites without a migration artifact and is refused on
  any environment that already has migration history.
- **Generated SDKs** — one complete client package per `generator` block, in
  the generator's `language`, with typed send methods per event type plus
  `schemas.json` and a copy of the schema.
- **The Standard Webhooks envelope** — every `event` block is enforced against
  it: a `type` discriminator, a `data` payload and a `timestamp`.

---

## 2. The `.repost` language

### 2.1 Workspace layout

```
.env                     # REPOST_SEND_API_KEY and REPOST_TOKEN — gitignored by `init`
repost/
  schema.repost          # single-file form, what `init` writes
  schema/                # OR a directory of *.repost files (same namespace)
  migrations/
    20260821101500_init/
```

In the directory form, write one declaration per file, named after its keyword
and the declaration in kebab-case: `config.repost` for the `generator` blocks,
then `type-book.repost`, `model-book.repost`, `enum-currency.repost`,
`event-book-created.repost`. A workspace has one form, never both.

Discovery order: `./repost/schema.repost`, else `./repost/schema/`. Every
command takes `--schema <path>` to point elsewhere; the default covers the
common case. `init` scaffolds `repost/schema.repost`, `.env`, and `.gitignore`
entries `.env`, `**/.repost-sdk/`, `**/.repost-sdk-state/`. It takes
`--language` (the scaffolded generator's language), `--output` (its generated
source root), `--resource-output` and `--package-name` (required for Java and
Kotlin), `--client-name` (the generated client type, default `RepostClient`)
and `--namespace` (required for C#). A generator with an explicit `output` is
**committed by design** and must never be gitignored; the TypeScript default
lives in `node_modules` and is regenerated after every install. `init` refuses
to run if `repost/` already exists.

### 2.2 Blocks

There are five block kinds. Nothing else is valid.

#### `generator` — output configuration

```repost
generator sdk {
  language = "typescript"
  output   = "../generated/webhooks"
}
```

- `language` is required. `repost schema languages` lists the accepted values
  (`--json` gives `name`, `requiresOutput`, `suggestedOutput`).
- `output` is the generated source root. A **TypeScript** generator may omit it
  — the package lands in `node_modules/.repost/client` next to the resolved
  `@repost/client`, which re-exports it. **Every other language requires
  `output`.** Java and Kotlin additionally require `--resource-output` and
  `--package-name` at `init`; C# requires `--namespace`.
- Multiple `generator` blocks are allowed; `generate` emits one package each.

#### `enum` — a value set

An ordinary enumeration, used as a field type.

```repost
enum Currency {
  USD
  EUR
}
```

#### `type` — an event catalog

The block name is the **wire prefix**; each member is a wire suffix. A `///` doc
comment on a member becomes that event type's `description`, unless the bound
`event` carries its own `@description` (§2.5).

```repost
type Book {
  /// A book was created
  created   // → "book.created"
  updated   // → "book.updated"
  deleted   // → "book.deleted"
}
```

The prefix is the block name lower-camel-cased (`Book` → `book`,
`StoreOrder` → `storeOrder`). Members are written in the case they should have
on the wire.

#### `model` — a composite payload shape

`model` has **composite** semantics: embed-by-value. There are no ids, no
relations, no database concepts — do not carry any Prisma habit here.

```repost
model Author {
  name  String
  email String?
}

model Book {
  title    String
  authors  Author[]
  price    Float
  currency Currency
  subtitle String?
}
```

A `model` may share its name with a `type` catalog (`type Book` + `model Book`);
that is the normal pairing of a catalog and its payload.

#### `event` — an event binding

Binds a catalog member to a payload. The Standard Webhooks envelope is enforced:
a `type` field carrying the required `@type(...)` discriminator, a `data` field,
and a `timestamp`.

```repost
event BookCreated {
  type      @type(Book.created)
  data      Book
  timestamp DateTime
}
```

`@type(<Catalog>.<member>)` is **required** on exactly one field, named `type`,
and its argument must resolve to a declared catalog member. It is the
discriminator; treat it the way Prisma treats `@id` — mandatory, one per block.

### 2.3 Scalar types

`String`, `Int`, `Float`, `Boolean`, `DateTime`, `Json`.

`Json` is any JSON value (it renders as an unconstrained `{}` in JSON Schema).
`DateTime` renders as an RFC 3339 `string`. There is **no** `Bytes`, no
`Decimal`, no `BigInt` — do not reach for a Prisma scalar that is not on this
list.

### 2.4 Arity

| form | meaning |
|---|---|
| `Name Type` | required, single |
| `Name Type?` | optional, single |
| `Name Type[]` | required list (may be empty) |
| `Name Type[]?` | optional list |

### 2.5 Attributes

- `@type(Catalog.member)` — the required event discriminator (see above).
- `@map("wire_key")` — the wire name of a field whose declared name differs
  (used when a source name is not `camelCase`).
- `@example(...)` — an example value for a field, or for an event's fields
  (see 2.7).
- `///` doc comments become `description` in the generated JSON Schema, on
  models, fields and catalog members; a `@description("...")` on a model or
  field wins over its `///`.
- Descriptions are Markdown. An event type's description (the `event`'s
  `@description`, else its member's `///`) renders as GitHub-flavoured
  Markdown with alerts (a quote opening `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`,
  `[!WARNING]` or `[!CAUTION]`), `mermaid` fences drawn as diagrams,
  `<details>` sections, `<Steps>` around `<Step title="...">` drawn as
  Repost's docs draw steps, and an event name in inline code linking to that
  event. In a backtick `@description`, fence a diagram with `~~~mermaid`. A
  model or field description renders inline Markdown only: code, emphasis,
  links.
- Any other tag in a description shows as written, and so does one that is
  never closed: write a placeholder as code (`` `<id>` ``). `<Steps>`, `<Step>`
  and their closing tags go on lines of their own, with a blank line between
  them and the text around them.
- A description is drawn with at most 16,384 characters, 2,000 table cells, 64
  levels of quotes, lists and indentation on one line, and 1,500 formatting
  marks. One over a limit still deploys, and shows as plain text.
- `//` is an ordinary comment and is not emitted.

### 2.6 Naming rules

- Block names are `PascalCase`; field names and catalog members are
  `camelCase`.
- A wire event-type name is exactly `<camelCase catalog>.<member>` — one dot,
  no dashes, no leading digits. A name that cannot be spelled that way is an
  error, not something to mangle.
- Per-language identifier rules (reserved words, casing collisions,
  synthesized-name collisions) are enforced by the generator as spanned
  diagnostics. A name that is legal in `.repost` can still be rejected for a
  specific target language — read the diagnostic, rename the field, and add
  `@map` to keep the wire name.

### 2.7 Examples

Put `@example(value)` on a model's field to give that field an example value.

The value is a literal of the field's type. The table below gives the form to
write for each type.

| field type | example |
|---|---|
| `String`, `Int`, `Float`, `Boolean` | `@example("1234.00")`, `@example(3)`, `@example(9.99)`, `@example(true)` |
| `DateTime` | an RFC 3339 string: `@example("2026-12-17T09:51:01.072Z")` |
| `Json` | JSON written in a string: `@example("{\"source\":\"api\"}")` |
| an enum | a member's name, bare: `@example(RETURNED)` |
| a list | `@example(["priority", "eu"])`, or `@example([])` |
| a model | the fields to set: `@example({ name: "Jane Doe" })` |
| a list of models | its one item, as the fields to set: `@example([{ sku: "TEE-1" }])` |
| an optional field | the above, or `@example(null)` |

On an `event`, an `@example({ field: value })` at the block level gives the
fields whose example differs for this event, as an object of the fields of its
`data` model. For each field, the event's example wins over the model field's
own.

An object names only the fields it lists: a nested model's object and the one
object of a list of models keep every field they do not name. A list of plain
values, `null` and `[]` are whole values: they replace what the field had. Keys
are the declared field names, never their `@map` wire names. An enum value is
the member's declared name, without quotes. A key may be written in quotes, as
pasted JSON has it: `fmt` writes it without.

```repost
model Payment {
  amount String        @example("1234.00")
  status PaymentStatus @example(APPROVED)
}

event PaymentReturned {
  type      @type(Payment.returned)
  data      Payment
  timestamp DateTime

  @example({ status: RETURNED })
}
```

Examples are public. The public event docs and the customer portal show them,
and test events send them.

Take each value from the application's own fixtures, seeds or API docs, in the
format the application really produces. Never use a real customer's data, a real
name or email, a secret or a token.

---

## 3. Compiler rules

Every diagnostic the validator can emit carries a stable id (`E###` for errors,
`W###` for warnings) and, where a concrete fix exists, a `hint`. `schema
validate --json` emits `{ severity, ruleId, file, line, col, message, hint }`
per diagnostic plus an `{ errors, warnings }` summary.

<!-- RULES:BEGIN — generated from `repost_schema::rules()`; the xtask drift
     guard fails if a registry id is missing here or an id here is unknown. -->
| id | severity | rule | fix |
|---|---|---|---|
| `E001` | error | wrong number of function arguments | Check the function signature and pass exactly the arguments it declares. |
| `E002` | error | required argument is missing | Add the named argument, or pass it positionally if the function accepts one. |
| `E003` | error | argument is not known | Remove the argument, or check its spelling against the ones this attribute accepts. |
| `E004` | error | no such argument | Remove the extra argument. |
| `E005` | error | attribute argument is missing | Add the missing argument inside the attribute's parentheses. |
| `E006` | error | attribute is applied more than once | Delete the repeated attribute; it may appear only once. |
| `E007` | error | attribute could not be parsed | Check the attribute's argument names, order and value types. |
| `E008` | error | attribute is not known | Remove the attribute, or check its spelling. `@type`, `@map`, `@default`, `@example`, `@description` and `@deprecated` are the ones the language defines. |
| `E009` | error | composite type field is invalid | — |
| `E010` | error | composite type is invalid | — |
| `E011` | error | configuration property has no value | Assign a value: `property = "value"`. |
| `E012` | error | datasource argument is missing | Add the missing argument to the datasource block. |
| `E013` | error | `directUrl` is no longer supported | Move the connection URL out of the schema. |
| `E014` | error | datasource is invalid | — |
| `E015` | error | datasource provider is not known | Check the provider name against the supported list. |
| `E016` | error | `shadowDatabaseUrl` is no longer supported | Move the connection URL out of the schema. |
| `E017` | error | `url` is no longer supported | Move the connection URL out of the schema. |
| `E018` | error | unknown function in `@default()` | Use one of `now()`, `uuid()` or `cuid()`, or write a literal value. |
| `E019` | error | argument is specified twice | Delete one of the two occurrences. |
| `E020` | error | catalog member is declared twice | Rename or delete one of the two members. |
| `E021` | error | composite type field is declared twice | Rename or delete one of the two fields. |
| `E022` | error | configuration key is set twice | Delete one of the two assignments. |
| `E023` | error | argument given both positionally and by name | Pass the argument once — either positionally or by name. |
| `E024` | error | two enums map to the same name | Give one of them a different `@@map` name. |
| `E025` | error | enum value is declared twice | Delete the repeated value. |
| `E026` | error | field is declared twice | Rename or delete one of the two fields. |
| `E027` | error | two models map to the same name | Give one of them a different `@@map` name. |
| `E028` | error | duplicate entry in the `schemas` array | Delete the repeated schema name. |
| `E029` | error | two top-level blocks share a name | Rename one of the two blocks: block names share a single namespace. |
| `E030` | error | two views map to the same name | Give one of them a different `@@map` name. |
| `E031` | error | enum is invalid | — |
| `E032` | error | `env()` takes one unnamed string | Write `env("VAR_NAME")`. |
| `E033` | error | environment variable is not set | Export the variable, or add it to `repost/.env`. |
| `E034` | error | field is invalid | — |
| `E035` | error | function call could not be evaluated | — |
| `E036` | error | generator argument is missing | Add the missing property to the generator block. |
| `E037` | error | two generators share the default output | Add an explicit `output` to at least one of them. |
| `E038` | error | two generators write to the same output | Give each generator a distinct `output`. |
| `E039` | error | generator needs an explicit output | Add `output = "<path>"` to the generator block. |
| `E040` | error | generator property was renamed | Use the new property name. |
| `E041` | error | generator language is not supported | Pick one of the supported languages; `repost schema languages` lists them. |
| `E042` | error | invalid unicode escape sequence | A unicode escape is `\u{...}` with 1-6 hexadecimal digits. |
| `E043` | error | name collides with a generated identifier | Rename the block or field so the generated client stays unambiguous. |
| `E044` | error | two names collapse to one in generated code | Rename one of them, or `@map` it. |
| `E045` | error | name is a reserved word in the target language | Rename it, or `@map` it to a different generated name. |
| `E046` | error | legacy syntax is no longer accepted | Optional fields are written `Type?` and lists `Type[]`. |
| `E047` | error | value is not valid for its literal type | Check the value's spelling and type. |
| `E048` | error | model is invalid | — |
| `E049` | error | model could not be read | — |
| `E050` | error | native types are not supported here | Remove the native type attribute. |
| `E051` | error | native type takes a different number of arguments | Pass exactly the arguments the native type declares. |
| `E052` | error | native type argument M is out of range | Lower the argument to the range the native type accepts. |
| `E053` | error | native type cannot be used on an id field | Choose a different native type for the id field. |
| `E054` | error | native type does not match the field type | Change the field type, or pick a compatible native type. |
| `E055` | error | native type cannot be indexed | Drop the index, or change the field's native type. |
| `E056` | error | native type could not be parsed | — |
| `E057` | error | native type argument is not allowed | Use one of the allowed values listed in the message. |
| `E058` | error | native type prefix is not a datasource name | Prefix the native type with the datasource's name. |
| `E059` | error | native type takes fewer optional arguments | Remove the extra arguments. |
| `E060` | error | scale is larger than precision | Lower the scale, or raise the precision. |
| `E061` | error | native type cannot be unique | Drop the uniqueness constraint, or change the field's native type. |
| `E062` | error | native type is not known | Check the native type's spelling against the connector's list. |
| `E063` | error | preview features belong in the generator block | Move `previewFeatures` to the generator block. |
| `E064` | error | preview feature is not known | Remove it, or use one of the listed preview features. |
| `E065` | error | property is not known | Remove the property, or check its spelling. |
| `E066` | error | `referentialIntegrity` and `relationMode` cannot co-occur | Keep only `relationMode`. |
| `E067` | error | name is a reserved scalar type | Rename the block: built-in scalar names cannot be redeclared. |
| `E068` | error | lists of primitive types are not supported here | Wrap the values in a model, or drop the `[]`. |
| `E069` | error | type is not a built-in scalar | Use one of the built-in scalar types. |
| `E070` | error | the `schemas` array is empty | Remove the property, or list at least one schema. |
| `E071` | error | `schemas` is not supported by this connector | Remove the `schemas` property. |
| `E072` | error | type is not declared | Declare a `model`, `enum` or `type` with that name, or use a built-in scalar. |
| `E073` | error | type is not declared (close match found) | Use the suggested name — declaration names are case-sensitive. |
| `E074` | error | unexpected token | Check the block for a missing brace, comma or type. |
| `E075` | error | unknown escape sequence in a string | Escape a backslash as `\\` — Windows-style paths need it. |
| `E076` | error | the schema is invalid | — |
| `E077` | error | value has the wrong kind | Supply a value of the expected kind. |
| `E078` | error | value has the wrong type | Supply a value of the expected type. |
| `E079` | error | example does not match the field type | — |
| `E080` | error | `null` example on a field that is not optional | Give a value: only an optional field takes `null`. |
| `E081` | error | example is not a member of the enum | Name one of the enum's members, without quotes. |
| `E082` | error | example names a field the model does not declare | Name the model's fields as they are declared; a `@map` wire name is not a field name. |
| `E083` | error | example gives a field twice | Keep one value for the field. |
| `E084` | error | example lists more than one object for a list of models | Keep one object: the schema describes one item of the list, and a sample shows one. |
| `E085` | error | attribute does not belong where it is written | Write it where the message says it goes, or remove it. |
| `E086` | error | `__proto__` as a key of the payload | Use another name: a JavaScript reader takes `__proto__` for an object's prototype, not for a key. |
| `W001` | warning | catalog member has no binding event | Declare an `event` bound to this member, or delete the member. |
| `W002` | warning | `@description` on an envelope field is not emitted | Describe the payload model's own fields instead. |
| `W003` | warning | `env()` ignores named arguments | Write `env("VAR_NAME")`. |
| `W004` | warning | field has a validation warning | — |
| `W005` | warning | generator property is not known | Check the spelling; unknown properties are kept as passthrough config. |
| `W006` | warning | emulated relation has no index | Add an index on the relation field. |
| `W007` | warning | preview feature is deprecated | Remove it from `previewFeatures`. |
| `W008` | warning | preview feature was renamed | Use the new name. |
| `W009` | warning | preview feature was renamed for this provider | Use the new name. |
| `W010` | warning | preview feature is now stable | Remove it from `previewFeatures`; the functionality is always on. |
| `W011` | warning | `referentialIntegrity` is deprecated | Use `relationMode` instead. |
| `W012` | warning | type, model or enum name is not PascalCase | Rename it to the spelling the message gives: `BankAccount`, `APIKey`. |
| `W013` | warning | type member or model field name is not camelCase | Rename it to the spelling the message gives: `verified`, `completedAt`. `@map("wire_key")` keeps a model field's wire name. |
| `W014` | warning | event is not named after the member it carries | Name the event after its member: `@type(BankAccount.verified)` is `event BankAccountVerified`. |
| `W015` | warning | `config.repost` does not hold exactly the generators | Keep every `generator` block in `config.repost`, and nothing else there. |
| `W016` | warning | schema file holds more than one declaration | Give each `type`, `model`, `enum` and `event` its own file. |
| `W017` | warning | schema file is not named after its declaration | Name the file `<keyword>-<kebab-case name>.repost`: `type-bank-account.repost` holds `type BankAccount`. |
| `W018` | warning | alert type is not known | Open the alert with `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` or `[!CAUTION]`; any other marker renders as a plain quote. |
| `W019` | warning | `mermaid` diagram is empty | Write the diagram between the fences, or remove the empty block. |
| `W020` | warning | `mermaid` fence is never closed | Close the diagram with a fence of the same character, at least as long as the opening one: `~~~` after `~~~mermaid`. |
| `W021` | warning | step tag draws no step | Write `<Steps>` and `<Step>` on lines of their own, each `<Step>` directly inside `<Steps>`; anywhere else they show as written. |
| `W022` | warning | `<Step>` has no title | Give the step its title: `<Step title="Create the payment">`. |
| `W023` | warning | tag is not one a description may write | Write text in angle brackets as code, or with a backslash before it: `\<id>`. |
| `W024` | warning | tag is never closed, or closes nothing | Close the tag in the block of Markdown that opens it. After text, a closing `</Step>` or `</details>` needs a blank line before it. |
| `W025` | warning | description is too large to draw | Shorten the description, or move part of it to a page of your docs and link to it. |
<!-- RULES:END -->

When you hit a diagnostic:

1. Read `ruleId` and `hint` first — the hint names the fix.
2. Fix the **cause** at the reported span. Never silence a diagnostic by
   deleting the construct that triggered it unless the user asked for that.
3. Re-run the loop (§5). Never report success while any diagnostic is
   outstanding.

---

## 4. Migrations, deploy and push

- **`migrate dev --name <name>`** diffs your working schema against the last
  committed migration. Nothing changed: it's a no-op. Something did: it writes
  `repost/migrations/<timestamp>_<name>/` and regenerates the clients, bumping
  the version of each event type whose payload changed. A change to a
  description, to an `@example` or to the order of a model's fields alone bumps
  no version, and the plan marks it `(metadata only)`.
  `--name` is **required** when you call it as a tool (the interactive prompt
  does not exist in-process). `--accept-removals` is how a removal proceeds
  without a prompt — see the next point for when you may pass it.
- **Removing an event type** requires explicit acceptance. The tool returns
  `{ removals: [...], confirm_required: true }`; you must show the user a card
  listing the removals and only re-call with `accept_removals: true` after they
  agree. Never pass it pre-emptively.
- **`migrate status`** reports migration health and writes nothing: clean, or
  non-zero on a fork, unmigrated changes, or a checksum mismatch. This is the CI
  gate.
- **`migrations list`** and **`migrations get <id>`** read the committed
  migration artifacts without touching them: the list names every
  `repost/migrations/<id>/` directory and its files; `get` returns the complete
  contents of one migration with a SHA-256 digest per file. Both take
  `--root <path>` (the workspace root, default: the current directory) and
  `--json` for the structured form. Use them to show the user what a
  migration contains before it is deployed.
- **`migrate deploy --environment <name>`** applies the committed migrations to
  a live environment. It requires a clean status and sends the head, the lineage
  and the accumulated `schemas.json`. `--dry-run` returns the plan (events
  added / changed / removed, whether the change is breaking, and the
  environment's migration-history state) instead of sending it.
- **`push --environment <name>`** deploys the current schema with **no**
  migration artifact — the dev/staging fast loop. **`push` is refused on any
  environment that already has migration history.** Say this to the user up
  front rather than letting them discover it from an error.
- `--force` / `--accept-replace` exist on the CLI for humans replacing a
  diverged deployed history. They are **not** available to you as a tool.

Both live-environment operations always show the user the dry-run plan on a
confirmation card before anything is sent.

---

## 5. Tools and the mandatory loop

| tool | what it does | writes? |
|---|---|---|
| `schema_validate` | parse + validate, returns diagnostics | no |
| `schema_languages` | the supported SDK languages | no |
| `schema_generate` with `check: true` | compares managed generated files | no |
| `schema_fmt` | formats `.repost` files in place, idempotent | yes |
| `schema_generate` | writes the SDK trees | yes |
| `schema_init` | scaffolds a `repost/` workspace | yes |
| `schema_migrate` | `migrate dev --name <name>` | yes |
| `schema_migrate_deploy` | applies migrations to a live environment | live |
| `schema_push` | pushes the schema to a live environment | live |

### The loop — not optional

**After every edit of a `.repost` file:** `schema_fmt` → `schema_validate`.

**Before claiming done:** `schema_generate` (writes), then `schema_generate`
with `check: true`.

**"Done" means all four of these are true:**

1. `schema_generate` has run and written the output,
2. `schema_generate --check` is green,
3. `schema_fmt --check` is clean,
4. `schema_validate` reports 0 errors.

**Edge case:** if `schema_fmt` fails because the file does not parse, skip
straight to `schema_validate`, fix the diagnostics, and only then format.

**Forbidden:**

- Reporting success with diagnostics outstanding.
- Skipping the loop because a change "looks trivial".
- Using `web_search` or any external source for `.repost` grammar or
  semantics.
- Inferring a rule from Prisma, GraphQL or Svix.

---

## 6. Examples

Canonical files ship next to this skill in `examples/`. They show **how to
express** a design — syntax, attributes, layout. They deliberately say nothing
about which events to create or how to name a domain.

- `examples/canonical.repost` — a generator, an enum, a catalog, a nested
  payload model, a payload model and an event binding, formatted exactly as
  `schema fmt` produces them.
