# Redis Sync

If several servers share one database, BORM can broadcast save, delete and save-all events over Redis, so every server's in-memory cache stays in step. It uses [Bit's RPS](https://github.com/BitByLogics/Bits-RPS), which must be on your classpath. RPS is not pulled in automatically.

```java
BormAPI bormAPI = new BormAPI(new File("database.sql"));

// Set up your RedisManager and RedisClient as described in Bit's RPS
RedisClient redisClient = ...;

bormAPI.setRedisHook(new BormRedisHook(bormAPI, redisClient));
```

Once the hook is set, `save()`, `saveAll()` and `delete()` publish a change event automatically. Other servers listening on the same Redis refresh the affected row, or the whole table for `saveAll()`, in their own cache.

## Things to know

* A refresh swaps the cached object for a fresh copy, so do not hold on to old references across a sync.
* For [transactional](Transactions) writes, events are sent only after the transaction commits.
* Servers using SQLite ignore these events.
* `saveAll()` on an empty cache with no callback sends nothing.
