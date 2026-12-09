# Capture details

Use this reference only for attach, recovery, or failure cases in `dottrace-capture`.

## Tool syntax and attach

All calls go through `execute_tool`, with parameters as separate whitespace-delimited tokens.
Quote values containing spaces. Available commands:

```text
dotTraceGetProfileConfigurations [--configurationName "<name>"]
dotTraceStartProfiling [--configurationName "<name>"] --profilingType timeline|sampling|tracing|lineByLine
dotTraceStopProfiling --sessionId "<sessionId>" --save true|false
dotTraceWaitForSnapshot --sessionId "<sessionId>" [--timeoutMs <milliseconds>]
dotTraceGetProfilingStatus --sessionId "<sessionId>"
dotTraceListProcessesForAttach [--includeNative true]
dotTraceAttachToProcess --pid <pid> [--configurationId <id>]
```

For attach: list processes first, match the requested process by name or command line, ask if
the PID is ambiguous, then attach. Attach is Sampling-only. The returned `sessionId` uses the
same stop/wait flow as a launched session. Stopping an attached session detaches the profiler from
the target process and leaves the process running.

## Session termination

Stopping a session with `dotTraceStopProfiling` terminates profiling:
- For a launched application, the profiler closes the launched application.
- For an attached process, the profiler detaches from the process without closing it.

## Recovery

`dotTraceWaitForSnapshot` is the normal blocking call, not a polling primitive. If the client
loses the connection, call `dotTraceGetProfilingStatus` once. If it is non-terminal, issue the
same wait again; otherwise read `snapshots[0].path`. Repeating stop is safe after a terminal
session; do not interleave stop and wait.

## Failure cases

- Capture-operation errors: surface the tool message verbatim and stop. An analysis license denial
  does not invalidate a completed capture; return its saved path and explain that analysis requires
  a dotUltimate entitlement, without retrying analysis.
- Launch errors such as permission denied: ask the user to run the target normally once or use
  a cross-platform target framework when the configuration targets .NET Framework on non-Windows.
- Unsupported runtime: surface the tool message and use another supported configuration.
- Completed Timeline with no snapshot path: ask before recapturing with Sampling.

The path can end in `.tmp` and may have segment files. Pass it unchanged to `dottrace-analyze`.
