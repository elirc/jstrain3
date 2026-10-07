# DeskPilot no-op updates

This course studies the staged change in [`deskpilot-clean/src/lib/store.ts`](https://github.com/elirc/deskpilot-clean/blob/ce66fd796de22362ab01b0a4fb50805dd301b1b1/src/lib/store.ts). `updateTicketFields` reads a JSON document, scopes a ticket by organization and id, normalizes a tags patch, records changed fields, updates `updatedAt`, appends a `ticket.updated` event, and persists through `writeDb`. The exact prior implementation is preserved in [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt). The regression is [`tests/runtime-ticket-noop.test.mjs`](../tests/runtime-ticket-noop.test.mjs), which loads the actual TypeScript store and uses real temporary files.

**Where the code lives.** This repository is a create-next-app scaffold. The changed store is not committed here. It lives in the separate repository [elirc/deskpilot-clean](https://github.com/elirc/deskpilot-clean) at `src/lib/store.ts`, and the link above is pinned to commit `ce66fd7`. The regression test loads `deskpilot-clean/src/lib/store.ts` relative to this repository's root. On a fresh clone it therefore fails all five cases with `Cannot resolve test source` until you clone that repository into place:

```text
git clone https://github.com/elirc/deskpilot-clean deskpilot-clean
node --experimental-vm-modules --test tests/runtime-ticket-noop.test.mjs
```

No `npm install` is needed: the loader strips TypeScript with Node's built-in `stripTypeScriptTypes` (Node 22.13+), and the store imports only `node:` modules and `seed-data.ts`.

The bounded behavior is no-op semantics. An empty patch or a patch equivalent to the stored fields returns the ticket while preserving its original timestamp, event history, JSON bytes, and write count. A real change updates the clock, writes exactly once, and records old and new field maps in one event. Organization mismatch and missing ticket both return null without writing. These details matter because a file-backed CRUD store uses a write as its durable side effect; a no-op should not look like an update to downstream readers.

The test fixes the clock at `2026-09-21T12:00:00.000Z`, seeds a previous timestamp, wraps `writeFile` to count calls, and deletes each temporary fixture afterward. It proves five cases: empty patch, equivalent normalized tags, real changes, wrong tenant, and missing ticket. It does not prove database transactions, multi-process atomicity, crash-safe replacement, HTTP behavior, or UI rendering. The later chapters map the source, explain normalization and event contracts, walk the exact change, teach debugging, and separate graded exercises from answers.

Read the source map before changing the store. Ask which facts come from the tenant-scoped read, which comparisons are semantic rather than textual, and which observable effects must be absent on a no-op. Then use the trace lab to predict file writes before looking at the assertions.
