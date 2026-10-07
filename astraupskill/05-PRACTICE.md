# Graduated practice

Set up the external checkout first (see the [course README](README.md)), then run `node --experimental-vm-modules --test tests/runtime-ticket-noop.test.mjs`. It should pass 5 of 5 before you start.

Use [`deskpilot-clean/src/lib/store.ts`](https://github.com/elirc/deskpilot-clean/blob/ce66fd796de22362ab01b0a4fb50805dd301b1b1/src/lib/store.ts), [`tests/runtime-ticket-noop.test.mjs`](../tests/runtime-ticket-noop.test.mjs), and [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt).

**Exercise 1, 2 points.** Predict `updatedAt`, event count, raw bytes, and write count for `updateTicketFields({orgId:'org-1',ticketId:'ticket-1'})`.

**Check:** test 1 (`tests/runtime-ticket-noop.test.mjs:27`). Swap in the snapshot as `store.ts` and this test goes red.

**Exercise 2, 3 points.** The stored tags are `['bug']`; input tags are `[' bug ', 'bug', '']`. Explain every normalization step and decide whether an event should exist.

**Check:** test 2 (line 31). Trace `Array.from(new Set(input.tags.map((tag) => tag.trim()).filter(Boolean)))` by hand first.

**Exercise 3, 3 points.** A caller supplies `orgId:'org-2'` for an existing id. Predict the return value and all persistence effects. Identify the data boundary that makes this safe.

**Check:** test 4 (line 43).

**Exercise 4, 4 points.** A real patch changes subject and priority with actor `agent-1`. Specify `oldValue`, `newValue`, event type, actor field, timestamp, and write count.

**Check:** test 3 (line 35).

**Exercise 5, 4 points.** Design a test that detects an accidental timestamp update on a no-op even if the function returns the right ticket. Name the clock and filesystem assertions.

**Check:** test 1 already pins `updatedAt` to the seeded `previous` value under the fixed `Clock`. Your design should say why the byte comparison (`f.raw() === f.original`) catches a timestamp write even if a future change stops returning the ticket.

**Exercise 6, 4 points.** Critique the process-local `writeQueue`: explain what it serializes and why it is not a multi-process transaction. Propose a follow-up test or operational constraint.

**Check (source reading):** `writeQueue` is a module-level promise chain (store.ts line 19, chained at lines 42–43). Your answer should say it orders writes only inside one Node process.

Grade exact state predictions 8 points, tenant reasoning 3, event contract 4, test design 3, and concurrency limits 2. Do not treat a temporary-file test as proof of crash safety.

As a senior extension, predict what happens when tags arrive in a different order. Decide whether order is part of this store’s semantic contract, and state what code or test would be needed if tags were intended to behave as an unordered set.
For each answer, name the observable assertion that would fail first if the implementation were wrong. This keeps the exercise tied to a concrete production boundary rather than a general preference about file stores.

**Senior review note, verified 2026-10-06 against deskpilot-clean@ce66fd7.** The fix added an early `if (Object.keys(newValue).length === 0) return ticket;` before `ticket.updatedAt = nowIso();`. The later `if (Object.keys(newValue).length > 0)` guard around the event push was left in place, and it is now always true. Leaving it there is harmless, but a reviewer should flag it: a dead guard tells the next reader that an empty change can still reach that line, and it cannot. Also note what happens to tags. `['bug','ui']` replaced by `['ui','bug']` fails the `JSON.stringify` comparison, so it records an update event. If tags are meant to be an unordered set, compare sorted copies and add a test for it.
