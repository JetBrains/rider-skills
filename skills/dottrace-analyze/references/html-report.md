# HTML Report

## Contents

- Strict schema
- Template (copy verbatim; fill values; drop optional sections)
- Inline method links
- Calling the tool

The report is generated **once, at the end of analysis**, from the data you've already
collected. The HTML skeleton is bundled with the dotTrace plugin — you do **not** read a
template, you do **not** write any file, and you do **not** shell out to
`open`/`xdg-open`/`start`. You produce a single JSON object matching the schema below and
hand it to the tool.

See SKILL.md "End of Analysis" for when the report may be *opened* (opening the editor tab
via `dotTraceShowAttachedReport` is unconditional and immediate in Full autonomous /
agent-embedded mode, but strictly opt-in everywhere else — but *attaching*/persisting the
same JSON via `dotTraceAttachReport` is unconditional in every mode, see
[Step 8](../SKILL.md#step-8-synthesize-output)) and `references/tool-parameters.md` for the
full parameter reference of both report tools.

## Strict schema

**This schema is strict.** The tool validates the payload before rendering and rejects
anything off-schema with a structured error listing each violation. If you stray, the call
fails (the agent then retries with the corrected payload — that's the loop, no silent drop
and no empty report).

Rules:

- **The set of top-level keys is closed.** The *only* accepted top-level keys are
  `snapshot`, `overview`, `findings`, `timeline`, `subsystems`, `topHotspots`, `memory`,
  `contention`, `verification`, `nextSteps`, `methodLinks`. Any other top-level key is
  **rejected** — the validation error names the offending key(s) and lists the allowed set.
  There is no "close enough": common improvisations like `keyFindings` (use `findings`),
  `subsystemBreakdown` (use `subsystems.breakdown`), `memoryAnalysis` (use `memory`),
  `actionPlan` / `actionItems` / `nextStep` (use `nextSteps`), or a top-level `hotspots`
  (use `topHotspots.items`) all fail.
- **Field names are exact.** Use the names in the schema verbatim — no synonyms, no reshuffling.
- **Required top-level keys**: `snapshot`, `overview`, `findings`. The call fails without them.
- **Optional sections**: `timeline`, `subsystems`, `topHotspots`, `memory`, `contention`,
  `verification`, `nextSteps`, `methodLinks` (see *Inline method links* below). Omit
  (or set to `null`) sections you didn't collect.
- **Item-level field names are also exact.** Per-row keys inside arrays must match the
  schema; e.g. a hotspot item is `{rank, method, kind, ownTimeMs, percent, ...}` — not
  `name`/`fqn` for the method, not `percentOfRunning`/`ownTimePct`/`pct` for the percent,
  not `callers` for the call path. Use the names in the template below.

## Template — copy this verbatim, fill the values, drop any optional section you don't have

```json
{
  "snapshot": {
    "path": "/absolute/path/to/snapshot.dtp",
    "type": "Timeline",                            // "Timeline" or "Performance"
    "durationMs": 40313,
    "sessionLabel": "checker_snapshot.dtp",        // optional
    "appType": "Background Worker / CPU-bound"     // optional
  },

  "overview": {
    "summary": "1-3 sentence executive summary of what the snapshot shows.",
    "keyNumbers": [
      { "label": "Wall clock",        "value": "40.3 s" },
      { "label": "Running",           "value": "151.8 s (10.5%)" },
      { "label": "Waiting",           "value": "1288.3 s (89.5%)" },
      { "label": "Allocated",         "value": "86.7 GiB (2.15 GiB/s)" },
      { "label": "Threads peak",      "value": "23 ThreadPool + 8 CLR Worker" }
    ]
  },

  "timeline": {                                    // OPTIONAL section
    "buckets": 50,                                 // optional
    "bucketWidthMs": 806,                          // optional
    "avgCpuPercent": 376,                          // optional
    "minCpuPercent": 214,                          // optional
    "maxCpuPercent": 449,                          // optional
    "intervals": [                                 // optional
      { "name": "Tasks",   "totalMs": 35270, "count": 10,   "notes": "Steady-state" },
      { "name": "Jitting", "totalMs": 2127,  "count": 1513, "notes": "Warmup cluster" }
    ],
    "observations": [                              // optional, string[]
      "No stop-the-world GC visible in the heatmap"
    ]
  },

  "subsystems": {                                  // OPTIONAL section
    "unit": "thread-seconds",                      // optional
    "breakdown": [                                 // required if `subsystems` present
      { "name": "GC Wait",         "seconds": 572.8, "percent": 39.8, "note": "Allocation-rate symptom" },
      { "name": "Lock contention", "seconds": 365.3, "percent": 25.4, "note": "ArrayPool contention" },
      { "name": "User code",       "seconds": 50.1,  "percent": 3.5,  "note": "" }
    ]
  },

  "topHotspots": {                                 // OPTIONAL section
    "filterApplied": "filterThreadState=running, minOwnTimePercent=0.5",
    "rolloutNotes": "All Rent leaves summed = 78s = 51% of running CPU.",
    "items": [                                     // required if `topHotspots` present
      {
        "rank": 1,
        "method": "System.Buffers.TlsOverPerCoreLockedStacksArrayPool<T>.Rent",
        "kind": "SYS",                             // "SYS" or "USR"
        "ownTimeMs": 27265,
        "percent": 18.0,
        "callPath": "SplitNode → GoDown → Brancher.Branch → Copy → Rent",
        "sourceFile": "Path/From/Repo/File.cs",    // optional — makes method name clickable in the report
        "sourceLine": 29,                          // optional — 1-based; navigates to this line
        "insight": "Why this matters / what to do",// optional
        "note": "Hottest leaf"                     // optional
      }
    ]
  },

  "memory": {                                      // OPTIONAL section
    "totalAllocatedFormatted": "86.7 GiB",         // optional, free-form display string
    "allocationRate": "2.15 GiB/s",                // optional, free-form display string
    "topAllocationPaths": [                        // optional
      {
        "rank": 1,
        "site": "StateTransitions.Copy",
        "callPath": "SplitNode → Copy → JIT_New",  // optional
        "sourceFile": "Path/From/Repo/File.cs",    // optional — makes site name clickable in the report
        "sourceLine": 42,                          // optional — 1-based; navigates to this line
        "bytesFormatted": "15.0 GB",
        "percent": 39
      }
    ],
    "observations": [                              // optional, string[]
      "Background GC absorbed the load concurrently"
    ],
    "insight": "Allocation-driven workload..."     // optional, single string
  },

  "contention": {                                  // OPTIONAL section
    "summary": "Lock contention is ~25% of thread time, dominated by ArrayPool.",
    "topLocks": [                                  // optional
      { "name": "TlsOverPerCoreLockedStacksArrayPool<byte>", "note": "Every Copy→Rent leaf" }
    ]
  },

  "findings": [                                    // REQUIRED (may be empty array)
    {
      "severity": "critical",                      // "critical" | "high" | "medium" | "low" | "info"
      "title": "Per-node ArrayPool rent dominates Running CPU",
      "evidence": [                                // string OR string[]
        "27.3s in one Rent leaf",
        "ArrayPool<byte>.Shared.Rent in Copy"
      ],
      "rootCause": "BoardMinified held a managed byte[] copied per branch",
      "impact": "Memory bandwidth saturated",      // optional, free-form string
      "impactPercent": 51,                         // optional, number (renders as badge)
      "recommendation": "Convert BoardMinified to a struct with a fixed _pieces[100] buffer"
    }
  ],

  "verification": {                                // OPTIONAL section
    "crossChecks": [                               // required if `verification` present
      { "check": "Running CPU vs Subsystem breakdown", "status": "ok",   "note": "match within 0.5%" },
      { "check": "Allocation rate vs GC pressure",     "status": "ok",   "note": "consistent with 23-worker fan-out" }
    ]
  },

  "nextSteps": [                                   // OPTIONAL: string[]
    "Re-profile after the refactor",
    "Remove explicit GC.Collect"
  ],

  "methodLinks": {                                 // OPTIONAL: see "Inline method links" below
    "StateTransitions.Copy":            { "sourceFile": "CheckersAI/StateTransitions.cs",            "sourceLine": 42 },
    "DynamicTreeSplitting.SplitNode":   { "sourceFile": "CheckersAI/TreeSearch/DynamicTreeSplitting.cs", "sourceLine": 139 },
    "Brancher.Branch":                  { "sourceFile": "CheckersAI/CheckersGameTree/Brancher.cs",   "sourceLine": 28 }
  }
}
```

## Inline method links

`methodLinks` is an optional top-level map. The renderer scans every prose field —
hero card title/lead/evidence/recommendation, every `findings[]` title and
title/evidence/rootCause/impact/recommendation, `overview.summary`,
`subsystems.breakdown[].note`, `topHotspots.items[].insight`/`note`,
`topHotspots.rolloutNotes`, `memory.observations[]`, `memory.insight`,
`contention.summary`, `contention.topLocks[].note`, `timeline.observations[]`,
`verification.crossChecks[].note`, and `nextSteps[]` — and wraps each *whole-word*
occurrence of a key in a clickable link that opens the file at the given line in
Rider.

Rules for using it well:

- **Register every user method you mention** in the report's findings, hero, or
  supporting prose. The whole point is that readers can jump to the code in one
  click; an unlinked mention defeats the purpose.
- **Use the FQN that actually appears in your prose** as the map key. The
  renderer does whole-word substring matching; if you write `StateTransitions.Copy`
  in evidence but key the map as `CheckersAI.StateTransitions.Copy`, it won't
  match. If you mention the same method by two shapes (e.g. `Brancher.Branch`
  and `CheckersGameTree.Brancher.Branch`), add both keys pointing at the same
  source.
- **Longest-first wins** is built in, so `Foo.Bar.Baz` will match before `Foo.Bar`
  if both are registered. You do not need to order entries; the renderer sorts.
- **`sourceLine` is 1-based**; if you only know the file, omit it and the link
  opens at line 1.
- **Same paths as `topHotspots.items[].sourceFile`**: project-relative
  (resolved against the project root) is preferred; absolute paths also work.
  Reuse the exact paths you collected for hotspots — the agent harness already
  resolved them once via Grep/Glob during Step 5.
- **Per-row links on `topHotspots.items[]` and `memory.topAllocationPaths[]`
  still use their own `sourceFile`/`sourceLine`** — `methodLinks` does not replace
  them, it complements them by making prose mentions of those same methods
  clickable too. Typically the agent emits each hot method's source once on the
  hotspot row AND once in `methodLinks` so it lights up everywhere.
- Keep keys to **fully-qualified method names** (`Namespace.Class.Method` or
  `Class.Method` if unambiguous). Bare class names like `Brancher` will match
  inside any longer identifier that contains `Brancher` as a whole word and may
  produce surprising links — prefer `Class.Method` granularity.

## Calling the tool

Everything below is for `dotTraceAttachReport`, the only report tool that takes
`reportData` — see `references/tool-parameters.md` for when to call it (always, in every
mode) versus `dotTraceShowAttachedReport` (which takes no `reportData` at all, so none of
this escaping applies to it — just pass `snapshotPath` and optionally `title`).

Wrap the JSON payload in **double quotes** at the CLI layer, not single quotes — every
`reportData` value will eventually contain prose strings (`recommendation`, `evidence`,
`note`, `insight`, …), and English prose routinely contains apostrophes (`don't`,
`it's`, `others'`). Under single-quote wrapping the CLI tokenizer would close on the
first apostrophe and shred the JSON; the call then fails with
`Invalid argument format: '…'. Expected '--paramName value' format.`

Build the call in this exact order:

1. Serialize the report object to a **single-line** JSON string (no embedded newlines).
2. In that string, replace every `\` with `\\`.
3. Then replace every `"` with `\"`.
4. Wrap the result in literal `"` outer quotes.

Apostrophes are then literal characters inside the wrapping and need no escaping.
Result shape (illustrative — note that any `\"` already inside a JSON string value
becomes `\\\"` after step 2 + step 3):

```
dotTraceAttachReport --snapshotPath "/absolute/path/to/snapshot.dtp" --reportData "{\"snapshot\":{…},\"findings\":[{\"recommendation\":\"workers steal from each others' caches\"}]}" --title "dotTrace - MyApp"
```

`--snapshotPath` must be the exact same path string you passed to the other tools
(`dotTraceGetSnapshotInfo`, etc.) for this snapshot — that's what the saved analysis is
keyed on, not the copy inside `reportData.snapshot.path`. The two commonly read the same
value, but only `--snapshotPath` is guaranteed to match what the snapshot list looks up.

The `execute_tool` envelope ends up like:

```json
{"tool":"execute_tool","arguments":{"command":"dotTraceAttachReport --snapshotPath \"/absolute/path/to/snapshot.dtp\" --reportData \"<escaped JSON>\" --title \"dotTrace - MyApp\""}}
```

Keep the payload on one line. Typical payload is 1-5 KB; well within argument limits.
On success `dotTraceAttachReport` returns a short confirmation (not HTML) — the HTML is only
produced later, by `dotTraceShowAttachedReport`, which returns the absolute path it wrote
the seeded HTML to under the system temp directory.
