# Foreign Tables

A field can refer to another `BormObject`, or to a `List` or `Map` of them, by setting `foreignTable` to that object's table name. BORM stores the id or ids of the referenced objects and resolves them back into full objects when loading.

```java
public class ExamplePet extends BormObject {

    @Column(primaryKey = true)
    private UUID id;

    @Column
    private String name;

    public ExamplePet() {
    }

    public ExamplePet(UUID id, String name) {
        this.id = id;
        this.name = name;
    }

}
```

```java
public class ExamplePetTable extends BormTable<ExamplePet> {

    public ExamplePetTable(BormAPI bormAPI) {
        super(bormAPI, ExamplePet.class, "example_pets", true);
    }

}
```

## A single reference

```java
public class ExampleUser extends BormObject {

    @Column(primaryKey = true)
    private UUID id;

    @Column
    private long creationDate;

    @Column(foreignTable = "example_pets", cascadeDelete = true)
    private ExamplePet favoritePet;

    // constructors as before, now also taking an ExamplePet

}
```

## A list or map of references

```java
@Column(foreignTable = "example_pets", cascadeDelete = true)
private List<ExamplePet> pets;
```

BORM resolves every id in the collection in a single query rather than one query per entry.

## Cascading deletes

With `cascadeDelete = true`, deleting the `ExampleUser` also deletes its `favoritePet` or `pets` from `example_pets`. Inside a [transaction](Transactions), `delete(object, tx)` carries the same transaction through the cascade.

## Registration order

Tables can be registered in any order. If a table's foreign tables are not registered yet, BORM queues it and loads it once every one of them has loaded.

BORM only logs a warning if tables depend on each other in a cycle, so avoid cycles.

## Missing rows

If a referenced row no longer exists, the field loads as `null` (or is left out of the list) and a message is logged.

## No joins

BORM never joins. Foreign keys are always resolved as separate queries.
