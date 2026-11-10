# Queries

`table.query()` is a small filter, sort and limit builder for anything `loadDataByField` does not cover.

```java
exampleTable.query()
        .where("creationDate", QueryOperator.GREATER_THAN, cutoffTimestamp)
        .orderBy("creationDate", false) // false = descending
        .limit(10)
        .execute(users -> {
            // the 10 most recently created accounts, in that order
        });
```

## Builder methods

| Method | Description |
|---|---|
| `where(String fieldName, QueryOperator operator, Object value)` | Adds a condition. |
| `orderBy(String fieldName, boolean ascending)` | Sorts the result. |
| `limit(int limit)` | Caps the number of rows. |
| `execute(Consumer<List<O>> callback)` | Runs the query and passes the result to the callback. |

## Operators

`QueryOperator` has `EQUALS`, `NOT_EQUALS`, `GREATER_THAN`, `GREATER_THAN_OR_EQUAL`, `LESS_THAN`, `LESS_THAN_OR_EQUAL` and `LIKE`.

There is no `IS NULL` operator.

## Things to know

* Query results are **not** added to the table's cache, so a one-off scan over many rows does not pin them all in memory. Call `exampleTable.add(user, false)` yourself for any result you want kept.
* Queries wait for writes to the same table that were submitted before them, so a query always sees your earlier `add()` or `save()`. See [Threading and Ordering](Threading-and-Ordering).
* There are no joins. Foreign objects in the result are resolved as separate queries, and the result keeps its `ORDER BY` order.
