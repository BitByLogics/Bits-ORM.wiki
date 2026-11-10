# Upgrading from 1.x

2.0.0 changes a few signatures and defaults. The main ones:

## Breaking changes

* **The three-argument `BormTable` constructor no longer loads every row.** Pass `true` as the fourth argument (`loadData`) to preload every row, for example if you read `getDataMap()` right after startup. See [Tables and Loading](Tables-and-Loading).
* `getDataMap()`, `getColumnData()` and `getTables()` are read-only views. Use `add`, `unload` and `unloadAll` instead of changing them. `getFieldProcessors()` and `getPendingTables()` were removed.
* `executeStatement`, `executeQuery`, `executeBatch` and `transaction` return a `CompletableFuture` instead of `void`.
* `BormAPI(File)` throws `IllegalStateException` when the database file cannot be created, instead of returning a half-built instance.
* BORM's own `TypeToken` was removed. Use `net.bitbylogic.utils.reflection.TypeToken` from Bit's Utils.
* Table names must be plain identifiers (letters, digits, underscores). An invalid column name is skipped with a warning.
* `getDataSaveStatement` returns the SQL together with its bound values, and all statements are parameterized.
* The jar no longer shades its dependencies. HikariCP, Bit's Utils and the JDBC drivers are normal transitive dependencies. If you ship BORM inside a plugin, shade and relocate it yourself, see [Getting Started](Getting-Started).
* The dependency moved from JitPack to the Minebit repository: `net.bitbylogic:bits-orm`.

## Worth knowing

* The Redis hook, transactions and the query builder are new. See [Redis Sync](Redis-Sync), [Transactions](Transactions) and [Queries](Queries).
* Writes to one table are now ordered. See [Threading and Ordering](Threading-and-Ordering).

## 2.0.1

SQLite now starts when its driver is only visible through a plugin classloader, such as Paper's `libraries:` loader. You no longer need to register the driver yourself with `Class.forName`.

The full list is in the [CHANGELOG](https://github.com/BitByLogics/Bits-ORM/blob/master/CHANGELOG.md).
