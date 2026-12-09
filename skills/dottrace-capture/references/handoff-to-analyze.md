# Handoff to dottrace-analyze

Capture ends at capture. Do **not** analyze the snapshot in this skill — that is the job of the
companion **`dottrace-analyze`** skill, which reads the file through Rider's in-process tools.

The path comes from MCP, not from the user pasting it. `dotTraceWaitForSnapshot(sessionId)` is
the normal way to get it: it blocks until the session is terminal and returns the result — on a
`completed` status the snapshot path is in **`snapshots[0].path`** (with `snapshots[0].name`).
You do **not** poll `dotTraceGetProfilingStatus`. For an interactive capture, call
`dotTraceStopProfiling --save true` after the user confirms reproduction is complete, then wait
for the terminal result. For a self-terminating repro, `dotTraceWaitForSnapshot` is sufficient.
Keep the returned path for the successful capture result; hand it off only when analysis is
available and licensed in this session.

> **The path may end in `.tmp`, not `.dtp`.** While a session's data is in its temp dir,
> dotTrace writes `<name>.tmp` (+ `<name>.tmp.0000`, `.0001`, … segments) — the extension is
> `.tmp`, not `.dtp`. This is normal. `dottrace-analyze` opens a snapshot by content, so pass
> `snapshots[0].path` **verbatim** as the `--snapshotPath`; do not rename it and do not treat
> a `.tmp` path as invalid. (If `dottrace-analyze` asks for a `.dtp`, ignore the extension in
> its wording and give it the `.tmp` path you have.)

Always tell the user the exact saved path and profiling type. If analysis is available and
licensed in this session, give them a ready-to-paste prompt:

```
✅ Snapshot captured: <ABS_PATH>  (<profiling-type>)

Next, analyze it with the dottrace-analyze skill. Paste:

    Analyze snapshot <ABS_PATH> and give me the list of performance issues
```

Guidance:
- Pass the **absolute** path; quote it if it contains spaces. Pass it verbatim even if it ends
  in `.tmp` (see the note above).
- Analysis requires a dotUltimate entitlement. If `dottrace-analyze` or its tools are unavailable,
  or an analysis call is denied for licensing, do not retry or work around the gate. Preserve the
  successful capture result and explain that analysis requires the entitlement.
- When analysis is unavailable, report the capture without losing its path:

  ```text
  ✅ Snapshot captured: <ABS_PATH>  (<profiling-type>)

  Analysis requires a dotUltimate entitlement. The capture succeeded and is saved at the path above.
  ```

- The profiling type shapes the analysis:
  - **Timeline** → analyze reads it with its timeline tools (threads/GC/intervals) as well as
    the call tree. Mention that so the user knows the focus will be timeline-oriented.
  - **Sampling/Tracing/LineByLine** → analyze's call-tree workflow reads it directly.
- If you captured for a specific question ("why is startup slow", "which method dominates"),
  repeat that focus in the suggested prompt so analyze targets it.
- If `snapshots` was empty on `completed` (no path), Timeline was unsuitable for this capture —
  suggest recapturing the same scenario with Sampling. Don't hand off a missing path.
- If the user is already in Rider's AI Assistant, analyzing that path will trigger
  `dottrace-analyze`; no separate tool install is needed for analysis.
