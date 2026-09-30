# Testing and debugging the no-op boundary

Run the focused regression from this project root:

```text
node --experimental-vm-modules --test tests/runtime-ticket-noop.test.mjs
```

The test derives the staged project root from `import.meta.url`, creates a real temporary `data/deskpilot.json`, fixes `Date`, and wraps `node:fs/promises.writeFile` to count calls. The loader imports the actual store source. This combination proves file bytes, timestamps, events, tenant filtering, and write count without installing Next or exercising a browser.

Debug in order. First inspect the initial ticket and its `updatedAt`. Next send `{}` and assert the returned timestamp, raw file, and count. Then send equivalent tags and inspect the normalized comparison. For a real edit, parse the file and assert one event with exact old and new maps. Finally change only `orgId` or `ticketId` and verify null plus no write. A common false positive is checking only the returned object; the test also checks bytes and the write wrapper.

| Symptom | Likely cause | Check |
| --- | --- | --- |
| no-op changes timestamp | guard is after timestamp assignment | inspect order |
| equivalent tags write | comparison precedes normalization | inspect dedupe |
| wrong tenant mutates | lookup omits orgId | inspect filter |
| event exists without file write | side effects split incorrectly | count wrapper and bytes |

The harness does not prove atomic replacement, crash recovery, multi-process coordination, HTTP validation, or UI behavior. Those are separate checks for a JSON file store. Its claim is exact: five cases execute the real store with temporary files and deterministic time.
