---
name: dottrace-capture
description: >
  Start a free JetBrains dotTrace performance profiling session for a .NET app via Rider MCP
  tools, then hand the saved snapshot to dottrace-analyze when licensed analysis is available.
  Use for slow apps, high CPU, UI freezes, GC pauses, startup, contention, or regressions.
  Do not use for existing snapshots or memory snapshots. Analysis requires a dotUltimate entitlement.
---

# Profiling Capture (MCP)

Start a dotTrace session, save the snapshot, and hand its path to **`dottrace-analyze`** when
licensed analysis is available.
Use Rider MCP tools through the universal `execute_tool` wrapper; do not use a CLI, scripts,
or manual saving in the UI.

Capture is free and does not require a dotUltimate entitlement. It requires Rider with its MCP
server enabled and a supported .NET application or run configuration.

## Scope

Use this skill whenever a .NET app needs a fresh performance capture: slow code or startup,
high CPU, tail latency, UI freezes, GC pauses, lock/thread contention, or a regression.
Symptom-only requests also require a fresh capture. Do not inspect an existing `.dtp` or `.tmp`
unless the user explicitly asks to analyze it; hand that request to `dottrace-analyze`.
Use dotMemory for heap or memory snapshots.

## Tool calls

Invoke every dotTrace tool as `execute_tool(command="<tool> <arguments>")`.
Parameters use separate tokens (`--name value`), never `--name=value`; quote values with
spaces. The essential commands are:

```text
dotTraceGetProfileConfigurations
dotTraceStartProfiling --profilingType timeline
dotTraceStopProfiling --sessionId "<sessionId>" --save true
dotTraceWaitForSnapshot --sessionId "<sessionId>"
dotTraceGetProfilingStatus --sessionId "<sessionId>"
```

The complete command reference, attach flow, and recovery details are in
`references/capture-details.md`.

## Workflow

### 1. Select the profiling type

The first capture is always **Timeline**, including CPU or hot-method questions. It provides
the broadest wall-clock, thread, GC, and interval data. Use Sampling only after an empty
Timeline snapshot or when the user explicitly requests it. Use Tracing or LineByLine only for
explicit exact-count or per-line investigations. See `references/profiling-types.md` for the
trade-offs.

### 2. Select the run configuration

Profile the selected Rider run configuration by default:

```text
execute_tool(command="dotTraceGetProfileConfigurations")
```

If the user names a target, pass that exact `configurationName` to the dotTrace commands. If
there is no selected configuration, call `get_run_configurations` and ask which one to use.
For an attach request, use the attach flow in `references/capture-details.md`; do not invent a
PID.

### 3. Start profiling

Save the returned `sessionId`:

```text
execute_tool(command="dotTraceStartProfiling --profilingType timeline")
```

For a named configuration:

```text
execute_tool(command="dotTraceStartProfiling --configurationName \"<name>\" --profilingType timeline")
```

The start result is asynchronous and normally has no snapshots yet.

### 4. Reproduce and save

For an interactive session, tell the user:

> Timeline profiling is recording. Reproduce the scenario now and reply when you are done; I
> will stop and save the profiling session.

After confirmation, call:

```text
execute_tool(command="dotTraceStopProfiling --sessionId \"<sessionId>\" --save true")
```

For a self-terminating workload, call `dotTraceWaitForSnapshot` immediately after start. Both
paths return the terminal result; read the saved path from `snapshots[0].path`. Do not poll.

If the wait was interrupted, use `dotTraceGetProfilingStatus` once to recover, then resume the
normal wait if the session is not terminal. Details are in `references/capture-details.md`.

### 5. Hand off

Stop at capture. Do not call analysis tools from this skill. Always preserve and return
`snapshots[0].path` verbatim, even when it ends in `.tmp`, and include the profiling type. If
`dottrace-analyze` is available for this session, hand off the path using
`references/handoff-to-analyze.md`; analysis requires a dotUltimate entitlement. If the analysis
skill/tool is unavailable or entitlement is denied, do not retry or route around the gate: report
the successful capture with its exact saved path and explain that analysis requires a dotUltimate
entitlement.

## Important outcomes

- If a capture operation fails, surface its error verbatim and stop. An analysis license denial
  does not invalidate a completed capture; keep the saved path and do not retry analysis.
- A launch failure is not an empty snapshot; surface the error and stop.
- If Timeline completes without a usable snapshot path, explain that the workload produced no
  usable Timeline data and ask whether to recapture the same scenario with Sampling.
- Attach is Sampling-only. If the user needs Timeline data, use a launch configuration instead,
  but do not launch when the user explicitly asked to attach to an already-running process.
- If the runtime is unsupported, surface the message and ask for a supported run configuration.

Read `references/capture-details.md` only for attach, recovery, or failure cases; do not load it
for the normal happy path.
