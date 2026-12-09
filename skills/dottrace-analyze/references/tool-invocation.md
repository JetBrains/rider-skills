# Tool Invocation — CLI Quoting, List Params, NodeIds, Examples

Detailed rules for building `execute_tool` commands for the dotTrace tools. See
SKILL.md "Tools" for the tool list and the `execute_tool(...)` usage shapes.

## Parameter syntax

Every parameter MUST be passed as two whitespace-separated tokens — `--paramName value`.
Do not use `--paramName=value`: the parser treats the whole `--name=val` token as a
parameter name and fails with `Parameter 'snapshotPath=…' requires a value`. Quote any
value that contains spaces.

## Quote choice matters

The CLI tokenizer treats both `'…'` and `"…"` as string delimiters. Single-quote
wrapping is fine for ASCII-only values (paths, filter item names) but **breaks the
moment the value contains an apostrophe** — `don't`, `it's`, `others'` etc. — because
the first apostrophe closes the wrapping token mid-value and the rest gets word-split,
producing `Invalid argument format: '…'. Expected '--paramName value' format.` Prefer
**double quotes** for any value whose contents could include prose (notably
`dotTraceAttachReport --reportData`); inside `"…"` the only escapes are `\"` and `\\`, and
apostrophes are literal data.

## List parameters

List parameters (e.g. `filterIntervals`, `eventTypes`, `filterThreads`, `filterSubsystems`,
`filterGcTypes`, etc.) are passed as a **single comma-separated string**. Items may contain
spaces — the parser only splits on `,` — which is important because real subsystem names
have spaces (`Lock contention`, `GC Wait`, `User code`, `File I/O`). Examples:

- No spaces in items: `--filterIntervals ui-freeze,gc,contention`
- Items with spaces (quote the whole value once so the CLI tokenizer keeps it as one arg):
  `--filterSubsystems "Lock contention,GC Wait,User code"`
- JSON-array form is also accepted: `--filterSubsystems '["Lock contention","GC Wait"]'`

Do **not** put a space after each comma (`ui-freeze, gc, contention`) — the CLI tokenizer
would split `gc` and `contention` into separate args and break parsing.

## NodeId values

`nodeId` values printed in the call-tree output are unsigned 64-bit decimals (e.g.
`14620723832765064704`). Always pass them back **verbatim, as a quoted JSON string**
(`"nodeId": "14620723832765064704"`). **Never send a `nodeId` as a bare JSON number** —
64-bit IDs exceed `double` precision, so an intermediate JSON layer can round the literal
(it then arrives as e.g. `1.46E19`) and the call silently drills into the wrong node. The
tool defensively re-parses scientific notation as a safety net, but that is not the
contract: emit the exact decimal string.

## Minimal examples

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetSnapshotInfo --snapshotPath '/Users/me/snap.dtp' --format compact"}}
```

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetSnapshotFilters --snapshotPath '/Users/me/snap.dtp' --format compact"}}
```

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetCallTree --snapshotPath '/Users/me/snap.dtp' --filterEvent memory --maxNodes 100 --format compact"}}
```

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetTimeline --snapshotPath '/Users/me/snap.dtp' --buckets 50 --filterIntervals ui-freeze,gc --format compact"}}
```

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetTimelineEvents --snapshotPath '/Users/me/snap.dtp' --eventTypes exception,sql --maxEvents 0 --format compact"}}
```

Drill-down (Step 5) — re-pass a saved `@NodeId` to expand a subtree:

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceGetCallTree --snapshotPath '/Users/me/snap.dtp' --nodeId 14620723832765064704 --minOwnTimePercent 0.5 --maxNodes 50 --format compact"}}
```
