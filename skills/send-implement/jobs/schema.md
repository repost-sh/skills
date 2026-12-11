# Job: schema

Writes the schema files of one task of `send-plan.md`. Run every `repost schema` command from the directory that holds `repost/`.

## Do

1. Create each file the task lists, one declaration per file. `repost schema init` scaffolds a one-file starter, which this layout replaces: do not run it.
2. Write each declaration in the forms below, with the task's names and the fields of the spec's payload table. Add nothing the spec left out. Write no description: the Document tasks do.
3. Run `repost schema fmt`, then `repost schema validate`. Fix each diagnostic where it points, following its hint, until there are no errors and no warnings.

## Files

| File | Holds |
|---|---|
| `config.repost` | Every `generator` block, and nothing else |
| `type-order.repost` | `type Order` |
| `model-order.repost` | `model Order` |
| `enum-order-status.repost` | `enum OrderStatus` |
| `event-order-completed.repost` | `event OrderCompleted` |

No other prefix exists. There is no `repost/schema.repost` beside the directory.

## Forms

```repost
generator sdk {
  language = "<language>"
  output   = "<output>"
}
```

```repost
type Order {
  completed
  cancelled
}
```

```repost
model Order {
  id          String
  status      OrderStatus
  amount      String
  currency    String
  customerId  String
  createdAt   DateTime
  completedAt DateTime?
}
```

```repost
enum OrderStatus {
  COMPLETED
  CANCELLED
}
```

```repost
event OrderCompleted {
  type      @type(Order.completed)
  data      Order
  timestamp DateTime
}
```

## Language

| Element | Rule |
|---|---|
| Keywords | `generator`, `type`, `model`, `enum`, `event`. Nothing else |
| `type` | One per entity, PascalCase. Members are camelCase, past tense. `Order.completed` is `order.completed` on the wire |
| `event` | One per member, named type plus member: `OrderCompleted`. Exactly the three fields shown; only the `@type(...)` argument and the `data` model change |
| `model` | A plain payload shape: no id attribute, no relations, no database attributes. Fields are camelCase |
| Field types | `String`, `Int`, `Float`, `Boolean`, `DateTime`, `Json`, an `enum`, another `model`. `Type?` is optional, `Type[]` is a list |
| `enum` | PascalCase. Values exactly as the application's API returns them |
| Descriptions | `///` and `@description`, written by the Document tasks from `descriptions.md`. `//` is a comment |
| `generator` | `language`, and each option the spec's Schema row gives. `output` is a path relative to `repost/schema/`. `repost schema languages --json` lists what each language requires |
| Languages | `typescript`, `go`, `python`, `java`, `kotlin`, `csharp`. A service in another language publishes over HTTP |
