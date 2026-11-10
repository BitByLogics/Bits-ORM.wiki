# Field Processors

A field processor converts a complex object into something a column can hold, and back again.

Say you want a column for this class:

```java
public class ComplexObject {

    private final String name;
    private final int favoriteNumber;
    private final String favoriteColor;

    public ComplexObject(String name, int favoriteNumber, String favoriteColor) {
        this.name = name;
        this.favoriteNumber = favoriteNumber;
        this.favoriteColor = favoriteColor;
    }

    public String getName() {
        return name;
    }

    public int getFavoriteNumber() {
        return favoriteNumber;
    }

    public String getFavoriteColor() {
        return favoriteColor;
    }

}
```

Implement `FieldProcessor`:

```java
public class ExampleFP implements FieldProcessor<ComplexObject> {

    @Override
    public Object processTo(ComplexObject object) {
        return String.format("%s:%s:%s", object.getName(), object.getFavoriteNumber(), object.getFavoriteColor());
    }

    @Override
    public ComplexObject processFrom(Object object) {
        String[] data = ((String) object).split(":");
        return new ComplexObject(data[0], Integer.parseInt(data[1]), data[2]);
    }

}
```

Register it on the `BormAPI` **before** you register any table that uses it:

```java
BormAPI bormAPI = new BormAPI(new File("database.sql"));

bormAPI.registerFieldProcessor(new TypeToken<>() {}, new ExampleFP());

bormAPI.registerTable(ExampleTable.class, table -> this.exampleTable = table);
```

`TypeToken` is `net.bitbylogic.utils.reflection.TypeToken` from Bit's Utils.

Every `@Column` field of type `ComplexObject` now goes through `ExampleFP`.

## Rules

* Only the first processor registered for a type is used.
* If a processor throws while reading a row, that row is skipped and the error is logged. The rest of the table still loads.

## Built-in processors

* `List<String>` is registered by default. A `NULL` column reads as an empty list.
* `BukkitLocationProcessor` handles Bukkit `Location`. You register it yourself, and it needs the Paper API. It stores the world name and **block** coordinates only, so decimals, yaw and pitch are not kept, and a world that is not loaded yields a location without a world.
