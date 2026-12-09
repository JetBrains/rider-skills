# App Type: IDE Plugin / Extension

> IntelliJ plugins, Rider backend, VS extensions, ReSharper — components running inside an IDE host.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. Read Lock Starvation (Long Read Holds Block Write)
  - 2. Expensive PSI Traversal
  - 3. Uncached Expensive Computations
  - 4. AST Loading Overhead
  - 5. Background Daemon Impact
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- Assemblies: `JetBrains.*`, `ReSharper.*`, `Microsoft.VisualStudio.*`
- Subsystems: PSI, Daemon, Shell, Project Model namespaces
- Thread names: "AWT-EventQueue" (IntelliJ), "Main" (Rider backend), "Daemon" threads
- Read/write lock patterns in method names (`ExecuteWithReadLock`, `WriteLock`)
- Relatively long durations with periodic activity (daemon analysis cycles)
- Multiple background threads for indexing, analysis, highlighting

## Primary Concern

**EDT/UI thread responsiveness** and **read/write lock contention**. Users perceive any >100ms freeze during typing.

## Triage Step (What to Check FIRST)

1. Identify the EDT/UI thread (highest payload, or named "AWT-EventQueue" / "Main")
2. Check waiting time on EDT: `tree --filter-thread=<edt-thread-id> --filter-thread-state=waiting --min-own-time=5%`
3. Check if background daemon threads are starving the write lock

## Top 5 Bottleneck Patterns

### 1. Read Lock Starvation (Long Read Holds Block Write)

**Detection:**
```bash
tree --filter-thread=<edt-thread-id> --filter-thread-state=waiting --min-own-time=5%
# → Look for WriteLock acquisition waiting

tree --filter-thread-state=running --min-own-time=1%
# → Look for methods holding read lock for long periods
```
- EDT waiting on write lock while daemon threads hold read lock
- `ExecuteWithReadLock` wrapping expensive computation
- Background threads with high running time under read lock

**Root cause:** Background analysis (resolve, type inference) holds read lock too long, blocking write actions (typing, refactoring).

**Fix:** Break work into small chunks with `ProgressManager.checkCanceled()`, yield read lock between iterations.

### 2. Expensive PSI Traversal

**Detection:**
```bash
tree --filter-thread-state=running --min-own-time=1%
# → Look for PSI methods: getText, getTextRange, getContainingFile, resolve
```
- `getText()`, `getTextRange()`, `getContainingFile()` with high own-time
- These traverse up to file root on each call — costly in deep trees
- High call count on PSI navigation methods

**Root cause:** Calling PSI traversal methods repeatedly in loops without caching.

**Fix:** Cache results in local variables, use stubs instead of full AST.

### 3. Uncached Expensive Computations

**Detection:**
```bash
tree --filter-thread-state=running --min-own-time=0.5%
# → Same resolve/inference method appearing thousands of times
```
- `resolve()`, type inference, control flow analysis appearing with very high call count
- Re-computing same results on every daemon pass

**Root cause:** Not using `CachedValue` / `CachedValuesManager`.

**Fix:** Cache with appropriate dependency tracking, use `CachedValue<T>`.

### 4. AST Loading Overhead

**Detection:**
```bash
tree --filter-event=memory --min-own-time=5%
# → Look for AST loading, file parsing methods
```
- Memory spikes during indexing or inspection
- Full AST loaded for files that should use stubs
- `PsiElement.getText()` triggering AST loading

**Root cause:** Accessing PSI elements that force full AST loading instead of using stub indices.

**Fix:** Use `StubBasedPsiElement` access, implement `StubIndex` for custom queries.

### 5. Background Daemon Impact

**Detection:**
```bash
timeline  # → THREADS section shows daemon threads and their CPU %
tree --filter-thread=<daemon-thread-id> --filter-thread-state=running --min-own-time=2%
```
- Background daemon threads consuming significant CPU
- Daemon work preventing UI thread from getting CPU time
- Analysis cycles taking too long

**Root cause:** Over-broad daemon scope, analyzing unchanged files, expensive inspections.

**Fix:** Narrow daemon scope, skip unchanged files, optimize inspections.

## Recommended Command Chains

### Full IDE Plugin Analysis Sequence

```bash
# 1. Overview
timeline
filters   # → ENUM thread section lists EDT, daemon, indexing threads

# 2. EDT responsiveness
tree --filter-thread=<edt-thread-id> --filter-thread-state=running --min-own-time=1%
tree --filter-thread=<edt-thread-id> --filter-thread-state=waiting --min-own-time=5%

# 3. Background thread impact
tree --filter-thread-state=running --min-own-time=1%

# 4. Lock contention
timeline --filter-interval=contention
tree --filter-thread-state=waiting --min-own-time=5%

# 5. Memory (AST loading, caching)
tree --filter-event=memory --min-own-time=5%

# 6. Line-level on hotspots
lines --node=<id>
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--filter-thread=<edt-thread-id>` | Isolate UI/EDT thread |
| `--filter-thread-state=waiting` | Find lock contention on EDT |
| `--filter-thread-state=running` | Find CPU-heavy read-lock-holding code |
| `--filter-interval=contention` | Lock contention timeline |
| `--filter-event=memory` | AST loading / cache overhead |

## Red Flags

- EDT waiting >100ms (blocks typing)
- Write lock waiting due to long read lock holds
- Same resolve/inference method called thousands of times (no caching)
- Memory spikes during indexing
- Daemon threads consuming >50% of total CPU

## Validation Checklist

- [ ] No EDT blocks >50ms during typing
- [ ] Write lock wait times reduced
- [ ] Cached computations show improved hit rates
- [ ] No AST loading for stub-accessible files