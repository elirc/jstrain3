# Codebase map: ticket fields to JSON bytes

The store entry point is [`deskpilot-clean/src/lib/store.ts`](https://github.com/elirc/deskpilot-clean/blob/ce66fd796de22362ab01b0a4fb50805dd301b1b1/src/lib/store.ts). `readDb` ensures `data/deskpilot.json` exists, reads it, and parses the aggregate. `writeDb` serializes writes through a process-local promise queue. `getTicketById` and `updateTicketFields` both filter by `orgId` and ticket id, which is the tenant boundary for this small application.

`updateTicketFields` reads once, finds the scoped ticket, and returns null when no match exists. It builds `oldValue` and `newValue` maps as it compares subject, priority, assignee, and tags. Tags are trimmed, empty values are removed, and duplicates are deduplicated before comparison. If `newValue` is empty, the function returns the existing object immediately. Otherwise it sets `updatedAt`, appends a `ticket.updated` event through `buildEvent`, and calls `writeDb`.

| Layer | Responsibility | Evidence |
| --- | --- | --- |
| file aggregate | durable tickets and events | `readDb`/`writeDb` |
| tenant lookup | prevent cross-org mutation | `orgId` plus id filter |
| patch semantics | compare fields and normalize tags | `updateTicketFields` |
| event contract | old/new values and actor | `buildEvent` |
| regression | bytes, writes, clock, tenant cases | `runtime-ticket-noop.test.mjs` |

The test helper [`tests/helpers/load-typescript.mjs`](../tests/helpers/load-typescript.mjs) loads production source with a temporary working directory and a `writeFile` counter. The snapshot [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt) lets a reviewer see the no-op guard as a bounded change. `createTicket`, comments, and status transitions share the same file but are outside this finding. Keeping those boundaries explicit prevents a no-op lesson from claiming a general persistence redesign.

A source review should follow the returned object and durable file separately: identity is learned from the scoped read, while persistence is established only after writeDb resolves. That distinction is useful when a future caller adds optimistic UI updates.