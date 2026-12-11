# Job: state map

Read-only. At most 20 tool calls. Return the two tables and nothing else. Write "not found" where a search found nothing.

Input: the scope.

## Do

1. From the dependency manifests and the connection settings, list every store the service writes: relational database, document store, key-value store, search index.
2. For each store, find its access layer, where its schema is declared, its write idiom, the layer writes are confined to (if any), and every database trigger or ORM lifecycle hook that writes.
3. List the entities in scope with one search for the schema's model declarations, and their state fields with one more. An enum is not an entity. Leave no entity out.
4. For each entity, find its owner: the foreign-key path to the table of an outside party (customer, organization, partner, merchant, tenant), or "none".

## Terms

| Term | Meaning |
|---|---|
| Write idiom | The exact call shape that inserts, updates, upserts or deletes: `db.order.update(`, `Order.objects.filter(...).update(`, `order.save(`, `UPDATE orders SET`, `findOneAndUpdate(`, `HSET order:` |
| State field | A status, state, phase or stage column; any enum column; a boolean that business code switches (`active`, `verified`, `frozen`); a nullable timestamp that marks a step (`approvedAt`, `revokedAt`, `deletedAt`) |

## Return

| Store | Access layer | Schema declared in | Write idiom | Writes confined to | Triggers and hooks |
|---|---|---|---|---|---|

| Entity | Declared in | Owner | State fields |
|---|---|---|---|
