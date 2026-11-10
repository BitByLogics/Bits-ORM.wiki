# Getting Started

## Requirements

* Java 21
* MySQL 8+ or SQLite
* Your project must be compiled with the `-parameters` flag (below)
* Optional: [Bit's RPS](https://github.com/BitByLogics/Bits-RPS) for [Redis sync](Redis-Sync), and the Paper API if you use `BukkitLocationProcessor`. Neither is pulled in automatically.

## The `-parameters` flag

BORM reads constructor parameter names, so your code must be compiled with `-parameters`.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
    <configuration>
        <source>${java.version}</source>
        <target>${java.version}</target>
        <parameters>true</parameters>
    </configuration>
</plugin>
```

## Installation

Maven:

```xml
<repository>
    <id>minebit</id>
    <url>https://repo.minebit.dev/releases</url>
</repository>
```

```xml
<dependency>
    <groupId>net.bitbylogic</groupId>
    <artifactId>bits-orm</artifactId>
    <version>2.0.1</version>
</dependency>
```

Gradle:

```kotlin
repositories {
    maven("https://repo.minebit.dev/releases")
}

dependencies {
    implementation("net.bitbylogic:bits-orm:2.0.1")
}
```

BORM is a library. Its jar contains only BORM's own classes, and HikariCP, Bit's Utils and the SQLite and MySQL drivers arrive as normal transitive dependencies.

### Shipping BORM inside a plugin

Shade it and relocate it into your own package. This configuration is tested:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
                <relocations>
                    <relocation>
                        <pattern>net.bitbylogic.orm</pattern>
                        <shadedPattern>your.plugin.libs.orm</shadedPattern>
                    </relocation>
                    <relocation>
                        <pattern>net.bitbylogic.utils</pattern>
                        <shadedPattern>your.plugin.libs.utils</shadedPattern>
                    </relocation>
                    <relocation>
                        <pattern>com.zaxxer.hikari</pattern>
                        <shadedPattern>your.plugin.libs.hikari</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```

The `ServicesResourceTransformer` merges the drivers' service files so both JDBC drivers stay registered. Leave the JDBC drivers themselves unrelocated.

## Your first table

### 1. Create the API

`BormAPI` has three constructors:

* `BormAPI(String address, String database, String port, String username, String password)`: MySQL
* `BormAPI(HikariConfig config)`: MySQL, or SQLite when the JDBC URL contains `sqlite`
* `BormAPI(File databaseFile)`: SQLite. The file and its parent folders are created if needed.

```java
BormAPI bormAPI = new BormAPI(new File("database.sql"));
```

Call `bormAPI.close()` when you are done, for example in a plugin's `onDisable`. It lets queued writes finish before the connection pool closes.

### 2. Create an object

```java
public class ExampleUser extends BormObject {

    @Column(primaryKey = true)
    private UUID id;

    @Column
    private long creationDate;

    public ExampleUser() {

    }

    public ExampleUser(UUID id) {
        this.id = id;
        this.creationDate = System.currentTimeMillis();
    }

    public ExampleUser(UUID id, long creationDate) {
        this.id = id;
        this.creationDate = creationDate;
    }

}
```

The object needs an empty constructor and a constructor that takes every `@Column` field. See [Defining Objects](Defining-Objects).

### 3. Create and register a table

```java
public class ExampleTable extends BormTable<ExampleUser> {

    public ExampleTable(BormAPI bormAPI) {
        super(bormAPI, ExampleUser.class, "example_users", true);
    }

}
```

```java
bormAPI.registerTable(ExampleTable.class, table -> this.exampleTable = table);
```

Registration is asynchronous. The callback runs once the table exists and, if you asked for it, its data has loaded.

### 4. Save and delete

```java
ExampleUser user = new ExampleUser(UUID.randomUUID());
exampleTable.add(user);

user.save();
user.delete();
```

Next: [Tables and Loading](Tables-and-Loading).
