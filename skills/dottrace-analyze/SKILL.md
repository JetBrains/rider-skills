---
name: dottrace-analyze
description: >
  Analyze a specific existing JetBrains profiling snapshot (.dtp or in-session .tmp) using the
  bundled dotTrace tools. Use this skill only when the user provides or explicitly refers to an
  existing snapshot path/file and asks to analyze, inspect, compare, or report on it. The snapshot
  path is required input; never infer a snapshot from its filename or search snapshot directories.
  Do NOT use for symptom-only requests such as "help me find the UI freeze in my app", "what is
  slow", or "profile this app" without an explicit existing snapshot request — use
  dottrace-capture to collect a fresh performance snapshot first. Analysis requires a dotUltimate
  entitlement; installing this public skill does not grant access to licensed tools.
---

# Profiling Snapshot Analysis

Analyze a `.dtp` snapshot via the dotTrace tools. Follow the 8-step workflow below.

## Entry gate: an explicit snapshot is required

Use this skill only when the user has supplied or explicitly named an existing snapshot path/file
and requested analysis of that snapshot. A filename, a `.dtp`/`.tmp` visible in the project, or a
previous capture mentioned by the agent is not enough: you do not know what application, process,
scenario, or profiling mode it represents.

- **Explicit snapshot analysis request** — continue with this skill and analyze only the supplied
  path. Start with `dotTraceGetSnapshotInfo`; never infer the snapshot type or profiled scenario
  from its filename.
- **Symptom-only performance request with no explicit snapshot** — do not inspect existing files
  and do not ask the user to choose a snapshot. Hand off to `dottrace-capture` for a fresh
  performance capture. Examples include "help me find the UI freeze in my app", "what is slow", and
  "investigate this performance problem".
- **Ambiguous request mentioning both a symptom and a snapshot** — ask whether the user wants a
  fresh capture or analysis of the specifically named snapshot; do not guess.

### Locating a snapshot the user can see in the UI (optional)

You normally do not need this — the user gives you the path, or capture hands it to you. But if the
user refers to a snapshot by its **appearance in the dotTrace Snapshots list** ("the one I just
took", "the Timeline snapshot from yesterday", "the one named MyApp") without giving a path, do not
hunt on disk or guess the file name (the on-disk name often differs from the list entry). Instead
call the capture skill's read-only `dotTraceListRecentSnapshots` via `execute_tool`:

```
execute_tool(command="dotTraceListRecentSnapshots")
```

It returns the same entries the dotTrace Snapshots list shows — each with a meaningful `name`, the
absolute on-disk `path`, `profilingType` (a localized display string — match case-insensitively,
don't assume English), `startTimeUtc`, `sizeBytes`, and `isTemporary`. Snapshots whose index file
no longer exists on disk are already filtered out, so every returned `path` is openable. Match
the user's description against `name`/`profilingType`, then continue this skill's workflow with the
chosen `path`. If the user is ambiguous, list the candidates and ask once. This only resolves the
path; it is not a substitute for the explicit-snapshot gate above.

> **Prerequisite:** use this skill with Rider MCP tools and a valid dotUltimate entitlement.
> Installing the public skill does not grant access; analysis calls remain license-gated by
> Rider and the daemon. If a call returns a license error, surface it verbatim, stop snapshot
> analysis calls, and do not retry or route around the gate. If useful, continue with a normal
> source-based investigation without snapshot tooling.

> **`${SKILL_DIR}`** in this document is the skill's own resource directory; the agent harness
> resolves it automatically when you `!cat ${SKILL_DIR}/references/<file>.md`.

---

## Snapshot Types & Capabilities

`dotTraceGetSnapshotInfo` reports whether the snapshot is a **Timeline** or a **Performance**
snapshot. "Performance" covers all of the classic CPU profiling modes — **sampling, tracing,
and line-by-line**. The two types expose different capabilities; determine the type from
Step 1 and don't spend calls on tools or filters the snapshot doesn't support.

| Capability | Timeline | Performance (sampling / tracing / line-by-line) |
|---|---|---|
| `dotTraceGetSnapshotInfo` | ✅ duration + time range | ✅ (no time range — `TotalDuration` is null) |
| `dotTraceGetCallTree` | ✅ | ✅ — the primary (and essentially only) tool for these snapshots |
| `dotTraceGetSnapshotFilters` | ✅ filters populated | ✅ but every filter is reported **unavailable** |
| `dotTraceGetTimeline` | ✅ | ❌ returns "Timeline command is only available for timeline snapshots." |
| `dotTraceGetTimelineEvents` | ✅ | ❌ returns "Events command is only available for timeline snapshots." |
| Filters — `filterEvent`, `filterThreadState`, `filterFileIoDirection`, `filterSubsystems`, `filterThreads`, GC/allocated-type/cpu-core, … | ✅ | ❌ not available — **ignored** (a warning is logged), **never an error** |
| Time range — `timeRangeStart` / `timeRangeEnd` | ✅ | ❌ ignored (warning) |

**Performance-snapshot workflow:** run Step 1 (`Info` + `Filters`), confirm the type is
Performance, then go straight to `dotTraceGetCallTree` (Steps 4–6) using only the
`minOwnTimePercent` / `minTotalTimePercent` / `maxNodes` / `mergeMode` / `nodeId` knobs.
Skip the timeline heatmap, timeline events, time-range scoping, and every `--filter*`
option — they are inert here. Passing a filter is safe (the tool ignores it and logs
"The … filter is not available for this snapshot") but returns the same unfiltered tree,
so never rely on a filter to narrow a Performance result. `dotTraceGetSnapshotFilters`
on a Performance snapshot shows every group as `#unavailable` / `available=no` — that is
the expected, healthy state, not a defect.

---

## Tools

The skill is driven by seven dotTrace tools. Invoke each one through the universal
`execute_tool` wrapper — do **not** spawn any external process and do **not** attempt to
call the tools by their bare name.

| Tool | Purpose |
|------|---------|
| `dotTraceGetSnapshotInfo` | Snapshot metadata: duration, time range, active filters |
| `dotTraceGetSnapshotFilters` | Available filters and their items (use compact format to see items, json for availability only) |
| `dotTraceGetCallTree` | Call tree with hotspot identification (own-time / total-time, NodeIds for drill-down) |
| `dotTraceGetTimeline` | CPU/GC heatmap, interval channels, threads (timeline snapshots only) |
| `dotTraceGetTimelineEvents` | Individual timeline events with grouping (timeline snapshots only) |
| `dotTraceAttachReport` | Persist the report data onto the snapshot **without opening any UI** — call this unconditionally, in every mode including Full autonomous / agent-embedded, as soon as Step 8's dataset is ready (see [HTML Report](#html-report)) |
| `dotTraceShowAttachedReport` | Render the single most recently attached report — called immediately (no gate) in Full autonomous / agent-embedded mode, or only after the user opts in at [End of Analysis](#end-of-analysis) otherwise; reuses the data `dotTraceAttachReport` already persisted, no JSON resend needed |

All tools except `dotTraceAttachReport` and `dotTraceShowAttachedReport`
accept `format` = `compact` (default, AI-friendly) or `json`. **Stick with `compact`** for
analysis — it's terser and pre-parsed for agent consumption. Switch to `json` only when you
need structured fields for the report-seed JSON.

### Tool Capabilities

Use universal `execute_tool` to call each dotTrace tool:

- `execute_tool(command="dotTraceGetSnapshotInfo --snapshotPath ... --format ...")`
- `execute_tool(command="dotTraceGetSnapshotFilters --snapshotPath ... --format ...")`
- `execute_tool(command="dotTraceGetCallTree --snapshotPath ... --filterEvent ... --maxNodes ... --format ...")`
- `execute_tool(command="dotTraceGetTimeline --snapshotPath ... --buckets ... --filterIntervals ... --format ...")`
- `execute_tool(command="dotTraceGetTimelineEvents --snapshotPath ... --eventTypes ... --maxEvents ... --format ...")`

**Key syntax rules:** pass every parameter as two tokens — `--paramName value`, never
`--paramName=value`. Prefer **double quotes** for any value that could contain prose or
apostrophes (notably `--reportData`). List parameters are a **single comma-separated
string** with no space after commas. `nodeId`s are unsigned 64-bit decimals — pass them
back verbatim.

Full CLI quoting rules, list-parameter handling, `nodeId` notes, and copy-paste examples
(including drill-down): `!cat ${SKILL_DIR}/references/tool-invocation.md`

## Compact Output Conventions

All five non-report tools emit the same compact markers. Recognising them is required for the
workflow steps below:

- **`RADIO <name>`** — a radio-style filter group (only one of its items can be active). `RADIO thread-state` carries the `none`/`running`/`waiting` split, with the active value marked `*`. Same for `event` and `fileio-direction`.
- **`ENUM <name>`** — a multi-select enum filter group. Each item is one line; numeric prefix is the raw filter ID. `ENUM subsystem`, `ENUM thread`, `ENUM allocated-type`, etc.
- **`<<<`** — bucket-end marker on the timeline heatmap row. A row of "····|····<<<····" indicates the hot bucket; multiple `<<<` indicate a sustained hot region.
- **`@<NodeId>`** in the tree STACKS section — the unique 64-bit decimal identifier of that node. Save these literally; pass them back as `nodeId` to drill down.
- **`[SYS|USR]`** in tree LEGEND — `SYS` = system/framework code; `USR` = user code that should trigger source lookup (see Step 5).
- **Payload units** — nanoseconds for time/gc/jit/fileio filter modes (displayed as `ms` in the tree formatter, ÷1e6 already applied), bytes for `filterEvent=memory`. The unit appears in the STACKS header line.

## Invocation Mode

### Agent-Embedded (Autonomous)

Indicators: `$OUTDIR` set, `report.html` exists, surrounding workflow stages present, and the
surrounding workflow supplies an explicit snapshot path. **→ Run the full 8-step workflow
autonomously without pauses or questions.** If no explicit snapshot path is supplied, the entry
gate above still applies and a symptom-only request goes to `dottrace-capture`.

### Manual Invocation

The skill expects up to two inputs:
1. **Snapshot path(s)** — one or two `.dtp` file paths (required)
2. **Analysis focus** — what the user is looking for (optional)

**If the user explicitly requests snapshot analysis but provides no path**, ask via AskUserQuestion:
> Which existing snapshot would you like to analyze? Provide the full path to a `.dtp` or `.tmp`
> file (or two paths to compare).

Wait for the path(s) before continuing. Do not search the workspace for a candidate snapshot.
**Do not ask the user to pick an analysis mode** —
the mode is inferred from the prompt shape (see routing below).

**Mode routing** — evaluate in order, take the first match:

| Trigger | Mode | Behavior |
|---|---|---|
| Two `.dtp` paths, or prompt contains "compare" / "diff" / "before and after" | **Comparison** | See [Comparison Mode](#comparison-mode). Finishes with the "Open full report?" prompt. |
| Prompt asks for *a report* — contains "report", "make/produce/generate a report", "write up", "summary report", or similar | **Full autonomous** | Run the full 8-step workflow, then call `dotTraceAttachReport` followed immediately by `dotTraceShowAttachedReport` — both in the same turn, unconditionally, no prompt (see [HTML Report](#html-report)). No chat findings, no end-of-analysis prompt — a one-line "Report opened in the editor" ack is enough. The HTML IS the deliverable. |
| Prompt includes a specific question alongside the path (e.g. `/prof-dt-analyze snap.dtp why does opening a file freeze the UI?`) | **Specific question** | Tailor the workflow to that question — skip irrelevant steps, drill into the relevant subsystem/thread/time range. Present the issues-style chat list (see [Chat Presentation](#chat-presentation)) scoped to the question. Finishes with the "Open full report?" prompt. |
| Prompt contains "interactive", "step by step", "walk me through", "checkpoint", or similar | **Interactive** | Full 8-step workflow with checkpoints — pause after Step 1 ("snapshot at a glance") and after Step 4 (filtered hotspots — ask which methods to drill into, default top 3). Step 7 is a quick sanity check only. Present the issues-style chat list at the end. Finishes with the "Open full report?" prompt. See [Interactive Mode Checkpoints](#interactive-mode-checkpoints). |
| Otherwise | **Issues (default)** | Run Steps 1–5 of the workflow in full; run Step 6 (memory/GC) if `GC_PRESSURE` fires, **or** sustained allocation rate exceeds ~100 MiB/s, **or** an allocation-heavy app-type reference was loaded in Step 3; skip Step 7 as a user-facing block (keep verification internal). Present the issues-style chat list (see [Chat Presentation](#chat-presentation)). Finishes with the "Open full report?" prompt. |

Agent-Embedded mode (above) overrides all of this — it always runs the full workflow with no chat and produces the HTML report.

## Tool Parameters

All five analysis tools share common scoping parameters (`format`, radio filters like
`filterEvent`/`filterThreadState`/`filterFileIoDirection`, enum filters like
`filterThreads`/`filterSubsystems`/`filterGcTypes`, and `timeRangeStart`/`timeRangeEnd`).
`dotTraceGetCallTree` adds tree-shape params (`maxNodes`, `mergeMode`,
`minOwnTimePercent`/`minTotalTimePercent`, and `nodeId` drill-down);
`dotTraceGetTimeline` adds `buckets`/`filterIntervals`; `dotTraceGetTimelineEvents` adds
`eventTypes`/`maxEvents`; `dotTraceAttachReport` takes `snapshotPath`/`reportData`/`title` —
pass the same `snapshotPath` you used for the other tools, not just the copy inside
`reportData.snapshot.path`, or the saved analysis won't be findable from the snapshot list
(or from `dotTraceShowAttachedReport`, which takes only `snapshotPath`/`title` — no
`reportData`).

Full parameter reference — every filter, the `mergeMode` table, payload units, interval
channels, event types, and when each report tool may be called:
`!cat ${SKILL_DIR}/references/tool-parameters.md`

---

## Source Code — Required During Analysis

**Read source code while you're analyzing, not after.** Findings based on FQNs alone are
generic and unhelpful — the value-add is "what the code is actually doing". This is enforced
in Step 5 (Drill Down), but the rule applies any time you encounter a `USR`-tagged method
whose body you haven't seen.

- **Trigger**: any `USR` hotspot, or any method FQN whose semantics you're guessing at.
- **Find it**: `glob "**/ClassName.cs"` or `grep -r "class ClassName" --include="*.cs" -l`.
- **Specificity** (compare):
  - ❌ "Method is slow due to string operations"
  - ✅ "`Foo.Render` concatenates `node.Name` inside a `foreach` over `allNodes` (12K items) using string interpolation — each iteration allocates a new string. Use StringBuilder."

---

## App-Type Detection

After Step 1 (wide scan), detect the app type and load the matching reference for type-specific patterns.

| App Type | Key Signals | Reference |
|----------|------------|-----------|
| **GUI / Desktop** | UiFreeze intervals; Avalonia/WPF/WinForms assemblies; few threads with main UI thread | `!cat ${SKILL_DIR}/references/app-type-gui-desktop.md` |
| **Web Server / API** | HttpRequest intervals; many "CLR Worker" threads; ASP.NET/Kestrel | `!cat ${SKILL_DIR}/references/app-type-web-server.md` |
| **Console / CLI** | Short duration, no UI/HTTP; sustained CPU burst; few threads | `!cat ${SKILL_DIR}/references/app-type-console-cli.md` |
| **Background Worker** | Long duration; no UI/HTTP; steady-state; few-to-moderate threads | `!cat ${SKILL_DIR}/references/app-type-background-worker.md` |
| **IDE Plugin** | JetBrains/ReSharper/VS assemblies; PSI/Daemon subsystems | `!cat ${SKILL_DIR}/references/app-type-ide-plugin.md` |
| **Real-time / Game** | Unity/MonoGame assemblies; regular CPU pattern; frame-budget windows | `!cat ${SKILL_DIR}/references/app-type-realtime-game.md` |
| **Database-Heavy** | SqlCommand intervals high; SQL events >50; EF Core/Dapper/ADO.NET | `!cat ${SKILL_DIR}/references/app-type-database-heavy.md` |
| **Startup-Heavy** | Jitting dominates early buckets; CPU spike at start then settling | `!cat ${SKILL_DIR}/references/app-type-startup-heavy.md` |

Multiple types can match — apply the most specific, or combine. If no match, use generic workflow.

---

## 8-Step Analysis Workflow

### Step 1: Wide Scan — Gather All Orientation Data

Call these tools in parallel where possible:

- `dotTraceGetSnapshotInfo(snapshotPath)`
- `dotTraceGetSnapshotFilters(snapshotPath)`
- `dotTraceGetTimeline(snapshotPath)` — only meaningful for timeline snapshots
- `dotTraceGetTimelineEvents(snapshotPath, maxEvents=0)` — group summaries only

From these, extract: profiling mode, duration, Running vs Waiting breakdown (`RADIO thread-state`), System/Native/User split (`ENUM subsystem`), available filters, hot time regions (`<<<` buckets), interval activity, thread info, event counts/types. Also determine if the profiled app's source code is in the current repository.

#### Identifying the UI Thread (Critical for Avalonia/WPF apps)

The `dotTraceGetTimeline` THREADS uses friendly names but **on macOS the UI thread may not appear with a recognizable name**. Always cross-reference with the `thread` ENUM section of `dotTraceGetSnapshotFilters` (raw numeric IDs with payloads). The UI thread is typically:
- First entry in the ENUM thread list (lowest thread ID)
- Payload equal to full snapshot duration

**IMPORTANT:** Always run a per-thread tree for the UI thread — UI-specific bottlenecks are often invisible in the global aggregated view.

### Step 2: Heuristic Triage

Apply these heuristics against Step 1 data:

```
HEURISTIC: CPU_SPIKE [priority: high]
  IF any bucket CPU > 70% → mark time range for investigation

HEURISTIC: GC_PRESSURE [priority: high if gc_time/total > 10%]
  IF any bucket gc > 0ms OR BlockingGC events exist → investigate allocations

HEURISTIC: UI_FREEZE [priority: critical]
  IF UiFreeze interval heatmap exists → investigate UI thread during freeze windows

HEURISTIC: EXCEPTION_FLOOD [priority: medium-high]
  IF exception event count > 100 → investigate exception sources

HEURISTIC: SQL_ACTIVITY [priority: medium-high]
  IF SQL event count > 50 in short period → check for N+1 pattern

HEURISTIC: CONTENTION [priority: high]
  IF contention intervals active OR many threads show high waiting → investigate locks

HEURISTIC: IO_BOUND [priority: high]
  IF CPU utilization low AND FileIO/HTTP/SQL intervals active → I/O is bottleneck, not CPU

HEURISTIC: JITTING_OVERHEAD [priority: medium]
  IF jitting interval significant, especially in early buckets → startup/JIT overhead
```

**Anomaly thresholds:** GC time >10% = memory pressure. Waiting >50% total = blocking issue. Exceptions >100/min = anti-pattern. Thread count >3x cores = potential starvation. Single method >40% own-time = single bottleneck.

### Step 3: App-Type Detection + Targeted Investigation

Match app type from detection table above, load reference(s), apply type-specific triage.

For each triggered heuristic, run the targeted investigation:

- **CPU_SPIKE:** `dotTraceGetCallTree(snapshotPath, timeRangeStart=<hot>, timeRangeEnd=<hot>, minOwnTimePercent=2, maxNodes=30)`
- **GC_PRESSURE:** `dotTraceGetCallTree(snapshotPath, filterEvent="memory", minOwnTimePercent=5, maxNodes=30)`
- **UI_FREEZE:** `dotTraceGetCallTree(snapshotPath, timeRangeStart=<freeze>, timeRangeEnd=<freeze>, filterThreads=["<ui-id>"], filterThreadState="running", minOwnTimePercent=5)`
- **EXCEPTION_FLOOD:** `dotTraceGetTimelineEvents(snapshotPath, eventTypes=["exception"], maxEvents=30)`
- **SQL_ACTIVITY:** `dotTraceGetTimelineEvents(snapshotPath, eventTypes=["sql"], maxEvents=0)` (reveals N+1 patterns)
- **CONTENTION:** `dotTraceGetCallTree(snapshotPath, filterThreadState="waiting", minOwnTimePercent=5, maxNodes=30)`
- **IO_BOUND:** `dotTraceGetTimelineEvents(snapshotPath, eventTypes=["fileio"], maxEvents=0)` + `dotTraceGetTimeline(snapshotPath, filterIntervals=["fileio","http","sql"])`

### Step 4: Tree — Call Tree with Hotspot Identification

```
dotTraceGetCallTree(snapshotPath, filterThreadState="running", minOwnTimePercent=0.1)
```

Output has LEGEND (`<Id>: [SYS|USR] <Fqn>`) and STACKS (`<Path> @<NodeId> (<OwnPayload>; <TotalPayload>; <%>)`). Aggregate own-time by leaf method across all paths. Save **@NodeId** values for follow-up drill-downs.

**Filter noise:** Drop `System.Threading/Runtime/GC.*`, CLR JIT helpers, `[Native Frame]`, `[Waiting]` unless >10%. For hot framework methods, report the user-code caller. **Read source** for USR methods before characterizing. Present only actionable hotspots; briefly summarize where filtered-out time went.

**Deep recursive trees:** If the first tree attempt shows all nodes with ~0ms own-time and hits `maxNodes` before reaching leaves (common in Avalonia layout, WPF measure/arrange), increase to `maxNodes=200` or `maxNodes=300`. If leaves are still unreachable, report as "death by 1000 cuts" and focus on the recursive subtree's total time.

### Step 5: Drill Down — Subtree Expansion + Source Enrichment

For each top hotspot (top 5–8 by own time), drill in by passing the saved `@NodeId` back to
the tree tool with a tighter scope:

```
dotTraceGetCallTree(snapshotPath, nodeId=<NodeId>, minOwnTimePercent=0.5, maxNodes=50,
                    filterThreadState="running")   # <-- reuse the parent call's filters!
```

**`@NodeId` is bound to a filter context.** A node ID is the hash of its path-from-root, and that path differs under different filter combinations. When you drill in, you MUST reuse the **exact same** filter and merge settings that produced the parent tree — `filterEvent`, `filterThreadState`, `filterFileIoDirection`, `filterThreads`, `filterSubsystems`, `filterFileIoFileNames`, `filterGcTypes`, `filterGcGens`, `filterGcHeaps`, `filterAllocatedTypes`, `filterActivatingThreads`, `filterCpuCores`, `timeRangeStart`, `timeRangeEnd`, and `mergeMode`. Dropping or changing any of these in the drill-down call will produce a "Node ... is not found in the cache" error. Thresholds (`minOwnTimePercent`, `minTotalTimePercent`, `maxNodes`) and `format` are the only knobs safe to tighten. If you need to switch filters, first re-issue the root call (no `nodeId`) under the new filters, then grab fresh `@NodeId`s from its output.

**Source code enrichment (MANDATORY for USR methods):** Find and read the source via Grep/Glob. Cross-reference hot frames with the actual code — look for expensive patterns (LINQ in loops, string concat, boxing, contention), high call frequency, algorithmic issues (O(n²), missing cache), and existing TODO/PERF comments. Record specific, source-informed insights. **Also record the source location** (`sourceFile` and `sourceLine` of the hot statement) on the corresponding `topHotspots.items[]` (and `memory.topAllocationPaths[]`) entry — and add the same method to the top-level `methodLinks` map so every prose mention of it (in the hero card, findings, summaries, and next steps) becomes clickable. See the "Inline method links" section of `references/html-report.md` for the map shape and matching rules.

### Step 6: Memory and GC Analysis

```
dotTraceGetCallTree(snapshotPath, filterEvent="memory", minOwnTimePercent=1)
dotTraceGetCallTree(snapshotPath, filterEvent="gc", minOwnTimePercent=1)   # if GC data available
```

Compare allocation patterns with CPU hotspots to identify allocation-heavy paths.

### Step 7: Cross-Validation and Verification

*Internal step — outputs are consumed by Step 8 verification, not surfaced in chat unless Full autonomous mode renders them into the HTML report (or Interactive mode is active, in which case a short sanity check is OK).*

**Cross-validate findings:**
- Compare hot region with a "normal" region — if suspect method is equally hot in both, it's not the regression cause
- Confirm that suspect methods account for the observed issues

**Verify key numbers** (wall time, CPU running/waiting, memory, GC, subsystem split, peak CPU, hotspot %) against the raw tool output from Steps 1-4. Flag and fix any discrepancy >5%.

### Step 8: Synthesize Output

Collect a comprehensive report dataset covering: snapshot overview, timeline summary, subsystem breakdown, top CPU hotspots (ranked), memory analysis, and key findings with severity, evidence, root cause, impact, max speedup estimate, and recommendation.

As soon as the dataset satisfies the schema's required keys (`snapshot`, `overview`,
`findings`), call `dotTraceAttachReport` with it **immediately and unconditionally, in every
mode — do not wait for the user to ask, and do not gate this on anything.** This is a silent
persistence step, not the deliverable: it opens no UI and needs no acknowledgement in chat.
If the dataset does *not* satisfy the schema (e.g. too little was collected to fill
`overview`/`findings`), skip `dotTraceAttachReport` and proceed straight to the chat output —
do not force a malformed attach.

- **Full autonomous mode / report-intent shortcut:** immediately after attaching, call
  `dotTraceShowAttachedReport` in the same turn, with no gate and no ask — this reuses the
  data just attached, so it needs no `reportData` (see [HTML Report](#html-report)). Do
  **not** also paste the report contents into chat — a one-line "Report opened in the
  editor" acknowledgement is enough.
- **Issues mode (default) / Specific-question mode / Comparison mode / Interactive mode:**
  do **not** call `dotTraceShowAttachedReport` yet. Emit the issues-style chat list
  described in [Chat Presentation](#chat-presentation) — **the issues list is still the
  chat deliverable; attaching the report does not change what you present.** Then run the
  opt-in *viewing* gate in [End of Analysis](#end-of-analysis): ask via `AskUserQuestion`
  and stop. `dotTraceShowAttachedReport` is called only in a later turn, and only if the
  user explicitly approves.

<a id="chat-presentation"></a>
#### Chat Presentation

The chat output is a **flat, ranked, numbered list of performance issues only.** No executive summary, no overview block, no key-number table. **Exception:** Comparison mode prepends a compact side-by-side deltas table before the issues list (see [Comparison Mode](#comparison-mode)) — that is the one allowed overview table.

Start the list with a single `## Issues` heading. Render each issue as **three separate Markdown blocks** with blank lines between them, so the chat UI shows clear visual separation instead of one flowing paragraph. Use this exact shape:

```
### N. [severity] Title naming the problem and the offending method/subsystem

1–3 sentences of plain-English explanation, with `file_path:line_number` references where known so they're clickable. Numbers (ms / %, allocated bytes, GC time) belong here as inline evidence — e.g. "27.3 s in `Rent`, ~18% of Running CPU".

**Fix:** one short recommendation line.
```

Then a blank line, then the next `### N+1. ...` block. Rules:

- `N` is a 1-based running number.
- `severity` is lowercased, in square brackets: `[critical]` / `[high]` / `[medium]` / `[low]`.
- The `### …` heading, the explanation paragraph, and the `**Fix:**` line MUST each be separated from the others by a blank line. Without the blank lines the chat renderer collapses them into a single flowing paragraph.
- Do not embed bullet lists inside an issue body — keep it prose so the three-block rhythm is preserved.
- Optional: insert `---` on its own line between issues if the chat surface still doesn't render heading separation cleanly. Default is no separator; rely on the heading.

**Do not include in chat:**

- Snapshot metadata (path, duration, app type).
- "Key numbers" / overview block (wall clock, running/waiting %, allocated GiB, thread peaks).
- Timeline heatmap or bucket stats.
- Subsystem breakdown tables.
- Verification / cross-check block.
- Per-hotspot raw ms/percent rows as a standalone table. Numbers belong inside an issue's explanation as evidence (e.g. "27.3 s in `Rent` — 51% of running CPU"), not as overview data.

Keep it tight: aim for **≤6 issues**, sorted by impact. If nothing of substance turns up, say so in one sentence rather than padding.

---

## Pitfalls

- **Performance snapshots (sampling/tracing/line-by-line)** support only `dotTraceGetSnapshotInfo` and `dotTraceGetCallTree` — `dotTraceGetTimeline`/`dotTraceGetTimelineEvents` error out, and every `--filter*` / time-range argument is inert (ignored with a warning, never an error, returns the unfiltered tree). The many `filterThreadState`/`filterEvent`/etc. examples in the workflow below apply to **timeline** snapshots; on a Performance snapshot drop them and lean on `minOwnTimePercent`/`mergeMode`/`nodeId`. See [Snapshot Types & Capabilities](#snapshot-types--capabilities).
- Always time-filter long snapshots — a 10-min snapshot with a 30s problem dilutes signals 20x.
- Focus on own-time, not total-time (a 90%-total / 0.1%-own method is just a coordinator).
- `filterEvent="memory"` changes payload units to bytes (not nanoseconds). Filter payloads are nanoseconds (÷1e9), memory is bytes (÷1024³).
- `@NodeId`s are filter-scoped — when drilling in, repeat the parent call's filters and `mergeMode` verbatim. Changing or dropping any filter on a drill-down call triggers "Node ... is not found in the cache". See [Step 5](#step-5-drill-down--subtree-expansion--source-enrichment).
- Call dotTrace tools **sequentially**, one at a time. The backend serializes all requests for the same snapshot anyway, so parallel `execute_tool` calls give no speedup — but interleaved responses make it easy to lose track of which `@NodeId` came from which filter context, and that's the #1 cause of cache-miss drill-down failures. Wait for each tool's response before issuing the next.
- A hot method could be running OR waiting — compare both thread states.
- Multiple root causes are common. "Death by 1000 cuts" — look at subsystem totals when no single method dominates.
- Use exact filter names from `dotTraceGetSnapshotFilters` (e.g., `memory` not `MemoryAllocations`).
- Thread-aggregated own times exceed wall time due to parallelism — expected.
- Each tool call opens the snapshot (can take ~1 min) — minimize calls and parallelize independent ones.

---

<a id="end-of-analysis"></a>
## End of Analysis

**Skip in agent-embedded mode and in Full autonomous mode** (including the report-intent shortcut) — there the deliverable IS the HTML report, generated unconditionally; no chat findings, no prompt.

For **Issues mode (default)**, **Specific-question mode**, **Comparison mode**, and **Interactive mode**: by the time you reach this section, `dotTraceAttachReport` has already been called (Step 8) — the report is persisted, unconditionally, regardless of what happens below. What remains **strictly opt-in** is *opening the HTML editor tab*: do that only if the user explicitly asks. After emitting the issues-style chat list, follow these steps in order:

1. **Ask** — issue **exactly one** `AskUserQuestion` **tool call** (this must be a real tool call, **not** a sentence like "Would you like the full report?" written in your chat text):

   > View the full HTML report?

   with options:
   - **Yes — open the HTML report**
   - **No, that's enough**

2. **Stop and wait** — **end your turn immediately after asking.** Do **not** call `dotTraceShowAttachedReport`, and do **not** call any other tool, in the same turn as the question. The issues list plus the question is your complete response; the user must answer first.

3. **Only on "Yes"** (in the user's next turn) → call `dotTraceShowAttachedReport(snapshotPath)` (see [HTML Report](#html-report)). This reuses the data `dotTraceAttachReport` already persisted in Step 8 — do **not** rebuild or resend the `reportData` JSON. Acknowledge with a single line ("Report opened in the editor"); do not duplicate the issues list.

4. **On "No, that's enough"** (or any other follow-up) → do **not** call `dotTraceShowAttachedReport`. The report stays attached (reopenable later from the snapshot list) even though it was never opened in this conversation. The user can ask follow-ups (drill into a method, investigate a thread, zoom into a time range, compare with another snapshot) at their own initiative.

> **Hard rule — do not open the editor tab for a report that wasn't asked for.** Outside Full autonomous / agent-embedded mode, calling `dotTraceShowAttachedReport` without a prior explicit "Yes" is a defect. The specific mistake to avoid: asking "Would you like the report?" as prose and then calling `dotTraceShowAttachedReport` anyway in the same turn (or before the user responds). The question MUST be an `AskUserQuestion` tool call, and the tab MUST wait for the user's answer in a separate turn. If the tool errors, surface the error — do not treat your own question as if the user already said yes.
>
> This rule governs *opening the tab* only. `dotTraceAttachReport` (Step 8) is the opposite: call it unconditionally whenever the dataset fits the schema, with no gate and no ask — silently persisting is not the same as showing.

Do not present any other "what's next" menu — the issues list is the answer; the report is the deeper-dive option.

<a id="interactive-mode-checkpoints"></a>
### Interactive Mode Checkpoints

These apply only when Interactive mode is triggered (see [Mode routing](#manual-invocation)):

- **After Step 1:** Present a compact "snapshot at a glance" summary, then ask whether to proceed.
- **After Step 4:** Present filtered hotspots, then ask which methods to drill into (default: top 3).
- **Step 7:** Quick sanity check only — no user-facing verification block.

### Comparison Mode

When two `.dtp` paths provided, or user says "compare"/"diff"/"before and after".
**Replaces the standard workflow entirely.**

1. **Parallel scan** — Run Step 1 on both snapshots.
2. **Side-by-side overview** — compact deltas table: wall time, running CPU %, waiting CPU %, allocated, GC time, and top-hotspot own-time per side with a delta column. Comparison is opt-in and deltas are the deliverable, so this is the one allowed exception to the "no overview tables" rule in [Chat Presentation](#chat-presentation).
3. **Hotspot diff** — methods improved (>20%), regressed (>20%), appeared/disappeared.
4. **Drill into changes** — `dotTraceGetCallTree` with `nodeId` on both for significant deltas.
5. **Emit issues-style chat list** of the regressions/improvements per [Chat Presentation](#chat-presentation) — each item explains what changed and why it matters. Place this after the deltas table from step 2. Before emitting it, assemble the comparison into the same report schema (see [HTML Report](#html-report)) and call `dotTraceAttachReport` with it immediately and unconditionally, exactly as in [Step 8](#step-8-synthesize-output) — no gate, no ask.
6. **Ask the user** — same "View the full HTML report?" prompt as above; on "Yes", call `dotTraceShowAttachedReport` rather than resending the comparison JSON (see [End of Analysis](#end-of-analysis)).

### HTML Report

The report is assembled **once, at the end of analysis**, from the data you've already
collected, as a single JSON object. You do **not** read a template file, write any file, or
shell out to `open`/`xdg-open`/`start`.

Hand the JSON to `dotTraceAttachReport` unconditionally, in every mode, as soon as it's ready
(see [Step 8](#step-8-synthesize-output)) — this only persists, it opens no UI. Then:

- **Full autonomous / agent-embedded mode:** call `dotTraceShowAttachedReport` immediately,
  in the same turn, with no prompt — the report is the deliverable.
- **Every other mode:** opening the editor tab is strictly opt-in: call
  `dotTraceShowAttachedReport` (no JSON needed — it reuses what was just attached) only
  after an explicit "Yes"; see [End of Analysis](#end-of-analysis).

The **strict schema**, the copy-paste **JSON template**, the **inline method links** rules,
and the exact **CLI escaping** for `--reportData` all live in the reference — read it before
generating a report:

`!cat ${SKILL_DIR}/references/html-report.md`

The payload is validated by the tool: required top-level keys are `snapshot`, `overview`,
`findings`; optional sections are `timeline`, `subsystems`, `topHotspots`, `memory`,
`contention`, `verification`, `nextSteps`, `methodLinks`. Off-schema payloads are rejected
with a structured error listing each violation — fix and reissue.
