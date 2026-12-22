# Descriptions

Every description is public. The recipient's developers read it on the event docs site, on the portal's Documentation page and in the generated clients.

Write only what the spec's fact tables say. A cell that says `unknown` stays out of the text.

## Where each one shows

| Written on | Shown | As |
|---|---|---|
| The `event` block, `@description` | The event's page on the docs site and in the portal; the client's send method | Markdown, with the blocks below |
| A catalog member, `///` | The same places, when the event has no `@description` | Markdown, with the blocks below |
| A field, `@description` | The field list on the event's page; the generated types | Inline Markdown: code, emphasis, links |
| A `model`, `///` | The generated types | Inline Markdown: code, emphasis, links |
| An `enum`, `///` | Only in the schema: a status's values are explained on the field that uses it | Plain text |

An event's description is GitHub-flavoured Markdown with four blocks of its own. An event name in inline code, such as `` `order.returned` ``, links to that event's page.

| Block | Written as |
|---|---|
| Alert | A quote whose first line is `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` or `[!CAUTION]` |
| Diagram | A `mermaid` fence. In a backtick string, fence it with `~~~mermaid` |
| Collapsible | `<details>`, its title in `<summary>` |
| Steps | `<Steps>` around `<Step title="...">`, a blank line around the Markdown in each step. A numbered list stays a list |

## Forms

| On | Form | Words |
|---|---|---|
| Catalog member | One sentence, past tense, ending with a period. Its subject is who or what acted | 8 to 15 |
| `event` | Two short paragraphs, a third when another event follows. Last in the block | 55 to 95 |
| `model` | A noun phrase ending with a period: what the payload is a snapshot of | 7 to 16 |
| Field | A noun phrase with no period. Fields and values in inline code | 7 to 14 |
| `enum` | A noun phrase ending with a period: what its values describe | 6 to 12 |

## The event description

| Paragraph | Says | From the fact columns |
|---|---|---|
| 1 | What happened in the business, and the fields that changed | Happens when; True in the payload then |
| 2 | What holds from now on: final or not, what is still null, whether it happens again | True in the payload then; Can repeat; Not this event when |
| 3 | The event that follows | Followed by |

- Talk to the reader: `you`, `your`, contractions.
- Lead with the fact. One to three sentences a paragraph.
- A payload field is `data.<field>`. Put fields, values and event names in inline code, each backtick written `` \` ``.
- Open each event of an entity differently.

```repost
event OrderCompleted {
  type      @type(Order.completed)
  data      Order
  timestamp DateTime

  @description(`You receive \`order.completed\` when the carrier confirms that the parcel was delivered. In the payload, \`data.status\` is \`COMPLETED\` and \`data.completedAt\` holds the time of the confirmation.

This is the final state of an order. Nothing about it changes afterwards, so it's safe to close the order on your side. It happens once per order.

An order that the recipient sends back gets \`order.returned\` instead.`)
}
```

```repost
event SalesChannelDisabled {
  type      @type(SalesChannel.disabled)
  data      SalesChannel
  timestamp DateTime

  @description(`A staff member disabled the sales channel during a review. In the payload, \`data.status\` is now \`DISABLED\`. New orders from this channel are refused. Orders already in progress keep going.

A channel can be disabled again after it was enabled, and each time gets its own event. \`salesChannel.enabled\` follows when the channel is restored.`)
}
```

## The other four

```repost
type Order {
  /// The carrier confirmed that the parcel was delivered.
  completed
  /// The customer cancelled the order before it was handed to the carrier.
  cancelled
}
```

```repost
/// Order placed by a customer, as it stands after the change.
model Order {
  id          String      @description("Public identifier of the order, prefixed with `ord_`")
  status      OrderStatus @description("Current state of the order: `PROCESSING` while the carrier has it, `COMPLETED` once it was delivered, `CANCELLED` when it was stopped before shipping")
  totalMinor  Int         @description("Total charged for the order, in minor units of currency")
  currency    String      @description("ISO 4217 code of the currency `totalMinor` is counted in")
  customerId  String      @description("Public identifier of the customer who placed the order")
  createdAt   DateTime    @description("UTC RFC 3339 timestamp when the order was placed")
  completedAt DateTime?   @description("UTC RFC 3339 timestamp when the carrier confirmed the delivery; null until the order completes")
}
```

```repost
/// Lifecycle state of an order.
enum OrderStatus {
  PROCESSING
  COMPLETED
  CANCELLED
}
```

| Field | Says |
|---|---|
| Id | What it identifies, and its prefix when it has one |
| Status | What it tracks, then each value with what it means |
| Amount | What is counted, and its unit |
| Currency | The standard of the code, and which amounts it applies to |
| Timestamp | `UTC RFC 3339 timestamp when`, then the moment |
| Optional | The same as above, then `; null` and the condition |
| Boolean | `Whether`, then the condition |
| List | What it lists, its order, and when it is empty |

## Never

| Never | Such as |
|---|---|
| A claim with no fact behind it, or a guess from a name | |
| A made-up example value | An id, an amount, a date |
| A field restated | `The id field`, `A string` |
| Delivery plumbing | Retries, ordering, deduplication, idempotency, signatures, how to write a handler |
| A formula | `Fires when` on every event, `Use this event to`, a bold label such as `**What happened**` |
| Internal words | Table, column, job and queue names; staff names; a provider the recipient never sees |
| Decoration | Emojis, any dash but the hyphen, `seamlessly`, `powerful`, `crucially` |
