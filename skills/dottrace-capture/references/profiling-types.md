# Profiling types

The dotTrace configuration's **mode** selects what is collected. **All modes write a
dotTrace snapshot** (the in-session capture path may end in `.tmp` rather than `.dtp` — both
are valid and `dottrace-analyze` opens them by content); the type only changes the data
inside the file, which `dottrace-analyze` detects automatically (it branches on the type from
`dotTraceGetSnapshotInfo`).

| Type (mode) | Overhead | What you get | Use when |
|------|----------|--------------|----------|
| **Timeline** | medium | Time-ordered events: threads, CPU/GC heatmap, UI freezes, HTTP, SQL, file I/O, contention | **Default.** Wall-clock problems, UI freezes, async/threading, GC pressure over time, "why is it slow". Analyze reads it with its `dotTraceGetTimeline*` tools. |
| **Sampling** | low | Statistical call tree, own/total CPU time per method | Recapture after an empty Timeline result when CPU/hot-method data is needed. Cleanest call-tree handoff; analyze's primary `dotTraceGetCallTree` workflow is built around it. |
| **Tracing** | high | Exact call counts + times (instrumented) | You need precise invocation counts, not samples. Advanced. |
| **Line-by-Line** | highest | Per-line timing inside methods | Drilling into one known-hot method. Advanced. |

## Default rule for capture
- The first capture for any supported request → **Timeline**, including CPU, hot-path, and
  "which method is slow" questions.
- An empty completed Timeline capture → suggest a Sampling recapture of the same scenario.
- Reach for Tracing / Line-by-Line only when the user explicitly needs exact counts or
  per-line detail; warn about the higher overhead (it can distort timings).

## Timeline vs Sampling for the handoff
Both are `.dtp` files; `dottrace-analyze` handles either. The first Timeline capture covers the
broadest set of questions (it carries the time-ordered/threading/GC/IO view). Use Sampling as the
fallback when the completed Timeline capture is empty, or when the user explicitly requests a
second capture in Sampling mode.

## How the type is chosen
- **`dotTraceStartProfiling`** defaults to the **Timeline** configuration for the run
  configuration's runtime (falling back to the active configuration, then the first available),
  so you get Timeline unless you override `--profilingType`.
- To force a specific type, pass `--profilingType timeline|sampling|tracing|lineByLine` — it
  is matched by the configuration's locale-independent type (not its localized name) and
  selects the matching saved configuration for that runtime in the same `start` call. If the
  requested type isn't available, the call fails listing the available types. Use
  `dotTraceGetProfileConfigurations` to see what's available first when unsure.

## Runtime (target framework)
`dotTraceStartProfiling` infers the runtime from the run configuration automatically — there is
no separate runtime argument. If start returns "not supported by dotTrace", the run
configuration's target runtime isn't profileable; try a different run config.
