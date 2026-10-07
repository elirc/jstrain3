# Trace lab: five update requests

Trace [`updateTicketFields`](https://github.com/elirc/deskpilot-clean/blob/ce66fd796de22362ab01b0a4fb50805dd301b1b1/src/lib/store.ts) with the fixture used by the runtime suite.

| Step | Empty patch | Equivalent tags | Real change | Wrong tenant | Missing id |
| --- | --- | --- | --- | --- | --- |
| scoped read | ticket | ticket | ticket | null | null |
| normalized diff | empty | empty | subject/priority | none | none |
| timestamp | unchanged | unchanged | fixed current | none | none |
| event | zero | zero | one | zero | zero |
| `writeFile` | zero | zero | one | zero | zero |
| return | ticket | ticket | changed ticket | null | null |

The trace’s key boundary is after comparison and before mutation. Empty or equivalent input returns from the function before `updatedAt`, `ticketEvents`, and `writeDb` change anything. The real-change column reaches all three durable effects. Tenant and missing columns stop at the scoped lookup; the same id alone is not enough authority.

Now trace the event payload. The old map is captured before assigning new fields, the new map contains only changed fields, and `buildEvent` adds organization, ticket, actor, type, and current creation time. The test’s fixed clock makes this inspectable. Finally, contrast the process-local write queue with the trace: it orders writes after a mutation decision, but it does not make two independent processes share a read lock or atomic compare-and-swap.

Use this table to debug a failure without jumping to the final JSON. The first unexpected effect identifies whether the defect is scoping, normalization, no-op ordering, event construction, or persistence.
