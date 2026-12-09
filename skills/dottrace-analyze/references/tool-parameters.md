# Tool Parameters — Full Reference

Full parameter reference for the five analysis tools and the two report tools
(`dotTraceAttachReport`, `dotTraceShowAttachedReport`). See SKILL.md "Tools" for the tool
list and `references/tool-invocation.md` for CLI quoting and list-parameter syntax.

## Common parameters (accepted by ALL five analysis tools)

`dotTraceGetSnapshotInfo`, `dotTraceGetSnapshotFilters`, `dotTraceGetCallTree`,
`dotTraceGetTimeline`, and `dotTraceGetTimelineEvents` all accept the same scoping parameters.
Pre-scope at the call site rather than calling `dotTraceGetCallTree` afterwards just to filter:

- `format`: `compact` (default) | `json`. See SKILL.md "Tools" for when to switch.
- **Radio filters** (pick one): `filterEvent` (`time`/`memory`/`gc`/`jit`/`fileio`), `filterThreadState` (`none`/`running`/`waiting`), `filterFileIoDirection` (`none`/`read`/`write`).
- **Enum filters** (multi-select, comma-separated string; items may contain spaces, quote the whole value once at the CLI level — e.g. `--filterSubsystems "Lock contention,GC Wait"`): `filterThreads`, `filterSubsystems`, `filterFileIoFileNames`, `filterGcTypes`, `filterGcGens`, `filterGcHeaps`, `filterAllocatedTypes`, `filterActivatingThreads`, `filterCpuCores`.
- **Time range** (timeline snapshots only): `timeRangeStart`, `timeRangeEnd`. Formats: `1000ms`, `1.5s`, `00:00:01.500`, `1000000000ns`.

`dotTraceGetCallTree` adds the tree-shape params below; `dotTraceGetTimeline` adds `buckets`
and `filterIntervals`; `dotTraceGetTimelineEvents` adds `eventTypes` and `maxEvents`.

## `dotTraceGetCallTree` filter parameters

**Radio filters** (pick one):
- `filterEvent`: `time`, `memory`, `gc`, `jit`, `fileio`
- `filterThreadState`: `none`, `running`, `waiting`
- `filterFileIoDirection`: `none`, `read`, `write`

**Enum filters** (pass as a list, multiple values OR-ed):
- `filterThreads` — numeric thread IDs from the `thread` enum in `dotTraceGetSnapshotFilters` (NOT friendly names)
- `filterSubsystems`, `filterFileIoFileNames`, `filterGcTypes`, `filterGcGens`, `filterGcHeaps`, `filterAllocatedTypes`, `filterActivatingThreads`, `filterCpuCores`

**Thresholds**: `minOwnTimePercent` (default `1.0`, always applied unless you pass `0`) and `minTotalTimePercent` (optional). The two are combined as logical AND — if you only want to filter on total time, also pass `minOwnTimePercent=0`, otherwise the default 1% own-time floor still applies.

**Time range** (timeline snapshots only): `timeRangeStart`, `timeRangeEnd`. Formats: `1000ms`, `1.5s`, `00:00:01.500`.

**Tree shape**: `maxNodes` caps output size; `mergeMode` controls how same-FQN frames collapse:

| `mergeMode` | Behavior | When to use |
|-------------|----------|-------------|
| `all` (default) | Collapses repeated same-FQN frames in a path and pass-through frames (own-time 0, single child) | Default for hotspot detection |
| `system` | Same as `all` but only collapses frames marked `SYS` | When you need to see the user-code shape verbatim but framework noise is in the way |
| `none` | No collapsing — every stack frame appears as its own node | Drill-down into recursion / pass-through chains; flame-graph-style raw output |

**Payload units**: nanoseconds (rendered as ms with one decimal) for `filterEvent` ∈ `time`/`gc`/`jit`/`fileio`; **bytes** for `filterEvent=memory`. The STACKS header line names the unit explicitly.

**Drill-down**: pass `nodeId` (the literal `@<NodeId>` decimal from a previous tree call, verbatim as a quoted string — never a bare JSON number) to expand a subtree. See the drill-down example and the `NodeId values` note in `references/tool-invocation.md`.

## `dotTraceGetTimeline` interval channels

`filterIntervals` accepts a list of: `ui-freeze`, `gc`, `http`, `tasks`, `jitting`, `fileio`, `sql`, `exception`, `contention`.

## `dotTraceGetTimelineEvents` event types

`eventTypes` accepts a list of: `exception`, `sql`, `http`, `fileio`, `jitting`, `debugoutput`, `contention`. `maxEvents=0` returns group summaries only (great for N+1 detection); omit for the default 100; positive integer caps the flat list.

## Report tools — `dotTraceAttachReport`, `dotTraceShowAttachedReport`

There are two report-related tools with two different preconditions. Picking the wrong
one is the single most common mistake in this skill — read this section before calling
either of them.

### `dotTraceAttachReport` — call unconditionally, no precondition, in every mode

**Call this in every mode, including Full autonomous / agent-embedded, as soon as Step 8's
dataset satisfies the schema's required keys.** It only persists the report onto the
snapshot — it opens no editor tab, needs no chat acknowledgement, and must **not** be gated
on an `AskUserQuestion` or on anything the user said. Skipping this call (or waiting for
consent first) is the defect this tool exists to prevent — the whole point is that the
analysis is saved even if the user never asks to see the HTML report.

- `snapshotPath` — **required**. The same absolute path you passed to the other tools (`dotTraceGetSnapshotInfo`, etc.) for this snapshot. This, not `reportData.snapshot.path`, is what the analysis gets saved against — pass the literal value you've already been using, don't retype or reformat it.
- `reportData` — **required**. A JSON object string matching the **strict schema** in `references/html-report.md`. The tool validates the payload and rejects anything off-schema with a structured error listing the violations. Do **not** invent field names; do **not** rename sections; do **not** add top-level keys outside the schema.
- `title` — optional display title. Defaults to a generated title with the date and finding count.

On success the tool returns a short confirmation (not HTML). A failure here is surfaced as
a tool error — fix the payload (or retry) rather than silently moving on, since persisting
is this tool's entire job.

### `dotTraceShowAttachedReport` — precondition depends on mode

**Full autonomous mode** (the prompt explicitly asked for *a report*) or **agent-embedded
mode**: call this immediately after `dotTraceAttachReport`, in the same turn, unconditionally
— the report is the deliverable, so there's no prompt to wait for.

**Issues / Specific-question / Comparison / Interactive mode**: call it **only after** the
user has explicitly answered **"Yes — open the HTML report"** to the End of Analysis (in
SKILL.md) `AskUserQuestion`, *in a later turn than the one in which you asked*. Never call
it speculatively, and **never in the same turn that you ask the report question**. When in
doubt, don't call it — emit the issues list and ask.

- `snapshotPath` — **required**. The same absolute path used with `dotTraceAttachReport` for this snapshot.
- `title` — optional editor-tab title override. Defaults to the title recorded when the analysis was attached.

There is **no `reportData` parameter** — it renders the single most recently attached
analysis for `snapshotPath` (never an older one), which `dotTraceAttachReport` already
persisted in Step 8. Do not reconstruct or resend the JSON. Fails with a clear error if
nothing was attached (call `dotTraceAttachReport` first).
