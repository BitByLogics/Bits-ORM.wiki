# Bit's ORM (BORM)

BORM maps Java objects to SQL tables. You describe a class with `@Column`, register a table, and BORM creates the table, saves, loads, caches and deletes the objects for you. It supports MySQL and SQLite and runs everything off the main thread.

Current release: **2.0.1**, published on `https://repo.minebit.dev/releases` as `net.bitbylogic:bits-orm`.

## Start here

1. [Getting Started](Getting-Started): requirements, installation and your first table
2. [Defining Objects](Defining-Objects): `BormObject`, `@Column`, data types and auto-increment keys
3. [Tables and Loading](Tables-and-Loading): registering tables, lazy loading, saving, deleting and hooks

## Going further

* [Foreign Tables](Foreign-Tables): references between objects and cascading deletes
* [Queries](Queries): filter, sort and limit
* [Transactions](Transactions): atomic multi-write blocks
* [Threading and Ordering](Threading-and-Ordering): which thread callbacks run on and how writes are ordered
* [Field Processors](Field-Processors): storing complex objects in a column
* [Redis Sync](Redis-Sync): keeping caches in step across servers

## Help

* [Troubleshooting](Troubleshooting)
* [Upgrading from 1.x](Upgrading-from-1.x)
* [CHANGELOG](https://github.com/BitByLogics/Bits-ORM/blob/master/CHANGELOG.md)
* [Issues](https://github.com/BitByLogics/Bits-ORM/issues)
