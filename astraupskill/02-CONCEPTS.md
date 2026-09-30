# No-op, normalization, and event semantics

CRUD updates should distinguish a request from a state change. A request with `{}` is not a mutation. A tags request such as `[' bug ', 'bug', '']` is also not a mutation when the stored value is `['bug']`, because the store’s semantic normalization produces the same set and order. The baseline changed `updatedAt` and rewrote JSON bytes even when it emitted no event. That mismatch could reorder a ticket list without an explanatory audit entry. The new guard preserves the existing absence of an event while also preventing the timestamp and file write.

The store compares each accepted field and fills `oldValue` and `newValue` only for differences. The no-op guard is:

```ts
if (Object.keys(newValue).length === 0) {
  return ticket;
}
ticket.updatedAt = nowIso();
db.ticketEvents.push(buildEvent({oldValue, newValue, eventType: "ticket.updated", ...}));
await writeDb(db);
```

The tenant filter is independent from equality. A matching id in another organization is not an equivalent ticket; it is absent from the actor’s data boundary and returns null without writing. A missing id follows the same safe result. The event is also a contract: real changes contain the old and new fields, actor id, organization, ticket id, event type, and a fixed current timestamp.

The clock is injected in the runtime harness by replacing the module global `Date`, so the test can prove the timestamp remains `2020-01-01...` on no-op and becomes the fixed current value on a real edit. This is deterministic clock control, not a claim about production time synchronization. The JSON store’s process-local queue serializes writes within one process; it does not add file locks or multi-process atomicity. Those limits shape the review questions.
