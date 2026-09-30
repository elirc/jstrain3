# Solutions and review rubric

**Exercise 1.** The original timestamp remains, event count remains zero, raw JSON bytes remain identical, and the write wrapper count is zero. The function returns the scoped ticket object.

**Exercise 2.** Trimming yields `bug`, the duplicate is removed, and the empty tag is filtered. The normalized array equals stored tags, so no `newValue`, timestamp, event, or write is produced.

**Exercise 3.** The return is null and all persistence counters remain zero. The lookup requires both organization and id, so a matching id in another tenant is outside the caller’s data boundary.

**Exercise 4.** `oldValue` is `{subject:'Login', priority:'low'}`; `newValue` is `{subject:'Reset login', priority:'high'}`. The event is `ticket.updated`, actor type is agent, actor id is `agent-1`, createdAt equals the fixed current clock, and one file write occurs.

**Exercise 5.** Freeze Date, save original bytes, call an equivalent patch, then assert returned timestamp equals the old timestamp, reread bytes equal the original string, and the wrapped write count is zero. A return-only assertion would miss the durable regression.

**Exercise 6.** `writeQueue` sequences calls within this Node process. Even two requests in one process can read the same old aggregate before their writes are queued, allowing the later snapshot to overwrite the earlier edit. Separate processes add another race; it is not a lock, transaction journal, or crash-safe rename protocol. A follow-up should use an OS lock or migrate to a database with transactions.

Review against [`snapshots/store.ts.original.txt`](snapshots/store.ts.original.txt). Approve when normalization precedes equality, the no-op guard precedes timestamp/event mutation, tenant and missing cases write nothing, and real changes preserve old/new event data. Reject claims of multiprocess atomicity.

A strong review also checks that the fixed clock is supplied through the VM global rather than by changing production time code. It should inspect the write wrapper and the raw file string, then list the database and multiprocess risks that remain outside this regression.
For the tag-order extension, order is significant in the current comparison because JSON.stringify compares arrays in order. Reversing two distinct tags records a change. Treating tags as an unordered set would require an explicit product choice, canonical ordering on both sides, and tests preserving the chosen display behavior. Do not silently add sorting as part of this no-op correction.
