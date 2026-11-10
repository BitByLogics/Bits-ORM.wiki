# Threading and Ordering

## Callbacks do not run on the main thread

Everything that touches the database runs on BORM's own threads. On Paper or Folia, schedule back onto the right thread before you touch the world or players.

On SQLite BORM uses a single daemon thread. On MySQL it uses a work-stealing pool alongside the connection pool.

## Futures and errors

`execute*` methods and `transaction` return a `CompletableFuture`. It completes exceptionally if the work failed, and the failure is also logged through the `BORM` logger together with the SQL.

Background failures are logged with their stack trace rather than printed.

## Write ordering

Writes to one table (`save`, `saveAll`, `delete`, `deleteAll`) reach the database in the order you submitted them, even on MySQL where a connection pool runs work in parallel. Writes to different tables run in parallel.

If you run your own statements, use `executeOrderedStatement` and `executeOrderedBatch` with the table name to join that table's order. The plain `executeStatement` and `executeBatch` are unordered.

## Read-your-writes

Reads on a table (`getDataFromDB`, `getDataFromDBBatch`, `loadData`, `loadDataByField` and `query()`) wait for writes to the same table that were submitted before them. A query therefore always sees your earlier `add()` or `save()`. For your own queries, use `executeQueryAfterWrites`.

## Shutting down

`close()` waits (up to 5 seconds) for the queued writes of each table, then shuts down the executor, then the connection pool. Call it in `onDisable`.

## Rules

* Transactions are not ordered against plain saves. See [Transactions](Transactions).
* Do not block on another `save()` or `delete()` from inside a transaction block.
