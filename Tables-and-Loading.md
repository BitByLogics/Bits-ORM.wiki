# Tables and Loading

## Creating a table

`BormTable` takes four arguments:

* `BormAPI`: the API the table runs its statements through
* the `BormObject` class: used to read the field information
* the table name
* `loadData`: whether to load every row into memory when the table is registered

```java
public class ExampleTable extends BormTable<ExampleUser> {

    public ExampleTable(BormAPI bormAPI) {
        super(bormAPI, ExampleUser.class, "example_users", true);
    }

}
```

Register it with `bormAPI.registerTable(ExampleTable.class, callback)`. Registration is asynchronous: the callback runs once the table exists and, if requested, its data has loaded. If a table cannot be created, for example because its object class has no usable constructor, an error is logged and the callback is never called.

Register any [field processors](Field-Processors) first.

## Lazy loading and unloading

The three-argument constructor leaves out `loadData`. The table then starts **empty**, which is the right default for a table that can grow to thousands of rows.

> The three-argument constructor loaded everything in 1.x. Since 2.0.0 it does not. Pass `true` as the fourth argument if you need every row in memory at startup.

Data still loads the first time it is asked for, through `getDataFromDB` or `getDataFromDBBatch`, and is cached from then on. Nothing evicts entries on its own, so unload them when you are done:

```java
// On join: load (or create) and use.
exampleTable.getDataFromDB(playerId, true, true, optionalUser -> {
    ExampleUser user = optionalUser.orElseGet(() -> new ExampleUser(playerId));
    exampleTable.add(user, false);
});

// On quit: persist, then drop from memory.
exampleUser.save();
exampleTable.unload(exampleUser);
```

`unload()` only removes the object from the cache. It never touches the database, so call `save()` first if you have unsaved changes. `unloadAll()` empties the whole cache.

`getDataMap()` is a read-only, live view of the cache. Use `add`, `unload` and `unloadAll` to change it.

## Adding, saving and deleting

```java
ExampleUser user = new ExampleUser(UUID.randomUUID());
exampleTable.add(user);

user.save();
user.delete();
```

Once an object has been added to a table, `save()` and `delete()` on the object work.

## Bulk operations and other lookups

```java
// Persist every currently loaded object in one batch
exampleTable.saveAll(unused -> System.out.println("Saved everyone!"));

// Delete every row and clear the cache
exampleTable.deleteAll();

// Load rows by a column other than the primary key
exampleTable.loadDataByField("creationDate", someTimestamp, () -> System.out.println("Loaded!"));

// Re-read one row and replace the cached object with the fresh copy
exampleTable.refresh(playerId, () -> System.out.println("Refreshed!"));
```

For anything beyond an equality match, see [Queries](Queries).

## Reacting to changes

Override these hooks on your table:

```java
public class ExampleTable extends BormTable<ExampleUser> {

    public ExampleTable(BormAPI bormAPI) {
        super(bormAPI, ExampleUser.class, "example_users", true);
    }

    @Override
    public void onDataLoaded() {
        // Called once every row has finished loading
    }

    @Override
    public void onDataAdded(ExampleUser user) {
        // Called whenever a user is added to the cache, via add() or after loading
    }

    @Override
    public void onDataUpdated(ExampleUser user) {
        // Called after a successful save()
    }

    @Override
    public void onDataDeleted(ExampleUser user) {
        // Called after a successful delete()
    }

}
```

For writes made inside a [transaction](Transactions), `onDataUpdated` and `onDataDeleted` run only after the transaction commits.
