# Worked change: guard the durable write

The baseline is [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt). The relevant flow reads a tenant-scoped ticket, computes field differences, and then needs to decide whether to touch durable state. The staged implementation makes the decision before changing the timestamp or event list:

```ts
if (Object.keys(newValue).length === 0) {
  return ticket;
}

ticket.updatedAt = nowIso();
db.ticketEvents.push(buildEvent({
  orgId: input.orgId,
  ticketId: ticket.id,
  actorType: "agent",
  actorUserId: input.actorUserId ?? null,
  eventType: "ticket.updated",
  oldValue,
  newValue,
}));
await writeDb(db);
return ticket;
```

The equality is semantic for tags. Input is trimmed, empty tags are removed, and duplicates are removed before comparison. Subject, priority, and assignee compare their stored values directly. The guard therefore protects more than an empty object: it protects equivalent normalized input from a timestamp, event, and file write.

The runtime test at [`tests/runtime-ticket-noop.test.mjs`](../tests/runtime-ticket-noop.test.mjs) uses actual `updateTicketFields`, a temporary JSON file, a fixed `Date`, and a wrapper around `writeFile`. It checks untouched bytes and zero writes for both no-op cases, one write and one event for a real change, and zero writes for wrong tenant and missing id. The old and new event maps are inspected, so a green result cannot be explained by an empty fixture.

The change does not add locks or alter the write queue. It establishes the application-level meaning of no change before persistence. A reviewer should compare the snapshot and current source and verify that every durable side effect remains after the guard.

The guard also means callers can safely use the returned ticket as the accepted in-memory state: no event or timestamp implies no durable transition. The JSON serialization remains unchanged for an equivalent request, which is stronger evidence than comparing parsed objects alone.