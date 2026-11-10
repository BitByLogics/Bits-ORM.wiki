# Troubleshooting

Errors from background work are logged through the `BORM` logger, with the SQL that failed. Check the server log first.

## My table callback never runs

A table that cannot be created logs an error and never calls its callback. A common cause is an object class without a usable constructor. The class needs an empty constructor and a constructor that takes every `@Column` field, and your project must be compiled with `-parameters`. See [Defining Objects](Defining-Objects) and [Getting Started](Getting-Started).

Also check that the table name and column names only use letters, digits and underscores.

## Saved data is missing after a restart

The three-argument `BormTable` constructor does not load rows at startup. Either load what you need with `getDataFromDB`, or pass `true` as the fourth constructor argument to preload every row. See [Tables and Loading](Tables-and-Loading).

## Duplicate rows after a restart

This usually comes from the same cause: the data was not loaded yet when the code created a new object with the same id. Wait for the registration callback, or load the row before you create it.

## Something touches a player or the world from a callback and fails

Callbacks run on BORM's own threads, not the main thread. Schedule back onto the server thread (or the right Folia region) first. See [Threading and Ordering](Threading-and-Ordering).

## A query does not show my latest save

Queries and loads wait for earlier writes to the same table, so this should not happen for `add`, `save` and `delete`. It can happen when you mix [transactions](Transactions) with plain saves on the same rows, because those are not ordered against each other. Wait for the transaction's future first.

## A column was added but the table does not have it

BORM does not migrate schemas. Alter the table yourself. See [Defining Objects](Defining-Objects).

## MySQL: a `String` primary key fails

On MySQL an inferred `TEXT` primary key is created as `VARCHAR(255)`. If you set `dataType` yourself, use a type MySQL can index.

## The cache holds an old object after a Redis refresh

A refresh swaps the cached object for a fresh copy. Do not keep references to old objects across a sync. See [Redis Sync](Redis-Sync).

## Still stuck

Open an [issue](https://github.com/BitByLogics/Bits-ORM/issues) with your BORM version, the database type, a minimal object and table, and the logged error.
