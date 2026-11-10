# Transactions

`save()` and `delete()` each use their own connection by default. When several writes must succeed or fail together, for example moving currency between two players, use `bormAPI.transaction(...)`. Every call made through the transaction shares one connection, and it commits only if the whole block finishes without throwing.

```java
bormAPI.transaction(tx -> {
    try {
        senderAccount.setBalance(senderAccount.getBalance() - amount);
        receiverAccount.setBalance(receiverAccount.getBalance() + amount);

        accountTable.save(senderAccount, tx);
        accountTable.save(receiverAccount, tx);
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}, success -> {
    if (!success) {
        System.out.println("Transfer failed, both sides rolled back.");
    }
});
```

`transaction` also returns a `CompletableFuture<Boolean>` that completes with whether the transaction committed.

## Rollback

If anything inside the block throws, every write made through that `tx` rolls back together. That includes cascaded deletes, because `delete(object, tx)` passes the same transaction through its cascade. A delete that is rolled back also puts the object back into the table's cache.

## Hooks

`onDataUpdated`, `onDataDeleted` and Redis notifications for transactional writes run only after the transaction commits. You can add your own:

* `tx.addAfterCommitHook(...)` runs on commit
* `tx.addRollbackHook(...)` runs on rollback

A hook that throws is logged and does not turn a committed transaction into a failure.

## Rules

* Transactions are not ordered against plain saves. If you mix them on the same rows, wait for the returned future first.
* Do not block waiting for the result of another `save()` or `delete()` from inside a transaction block. The block holds a database thread.
