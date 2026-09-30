# Graduated practice

Use [`deskpilot-clean/src/lib/store.ts`](../deskpilot-clean/src/lib/store.ts), [`tests/runtime-ticket-noop.test.mjs`](../tests/runtime-ticket-noop.test.mjs), and [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt).

**Exercise 1, 2 points.** Predict `updatedAt`, event count, raw bytes, and write count for `updateTicketFields({orgId:'org-1',ticketId:'ticket-1'})`.

**Exercise 2, 3 points.** The stored tags are `['bug']`; input tags are `[' bug ', 'bug', '']`. Explain every normalization step and decide whether an event should exist.

**Exercise 3, 3 points.** A caller supplies `orgId:'org-2'` for an existing id. Predict the return value and all persistence effects. Identify the data boundary that makes this safe.

**Exercise 4, 4 points.** A real patch changes subject and priority with actor `agent-1`. Specify `oldValue`, `newValue`, event type, actor field, timestamp, and write count.

**Exercise 5, 4 points.** Design a test that detects an accidental timestamp update on a no-op even if the function returns the right ticket. Name the clock and filesystem assertions.

**Exercise 6, 4 points.** Critique the process-local `writeQueue`: explain what it serializes and why it is not a multi-process transaction. Propose a follow-up test or operational constraint.

Grade exact state predictions 8 points, tenant reasoning 3, event contract 4, test design 3, and concurrency limits 2. Do not treat a temporary-file test as proof of crash safety.

As a senior extension, predict what happens when tags arrive in a different order. Decide whether order is part of this store’s semantic contract, and state what code or test would be needed if tags were intended to behave as an unordered set.
For each answer, name the observable assertion that would fail first if the implementation were wrong. This keeps the exercise tied to a concrete production boundary rather than a general preference about file stores.
