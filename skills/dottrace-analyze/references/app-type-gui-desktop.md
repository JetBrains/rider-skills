# App Type: GUI / Desktop Applications

> WPF, WinForms, Avalonia, MAUI, Electron/.NET — any app with a UI thread and event loop.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. UI Thread Blocking (Synchronous I/O, Locks, Task.Wait)
  - 2. Layout / Measure Pass Thrashing
  - 3. Data Binding / ViewModel Overhead
  - 4. GC-Induced Freezes
  - 5. Background-to-UI Marshaling Storm
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- **UiFreeze** interval heatmap present
- Thread named "Main", "UI", "AWT-EventQueue", or the first thread with full-duration payload
- Subsystems: WPF, Avalonia, WinForms namespaces visible
- Assemblies: `PresentationFramework`, `Avalonia.*`, `System.Windows.Forms`
- Relatively few threads (5-30 typical)

## Primary Concern

**UI responsiveness** — any >50ms block on UI thread is perceptible; >200ms is a visible freeze.

## Triage Step (What to Check FIRST)

1. Check `timeline --filter-interval=ui-freeze,gc` for freeze and GC intervals
2. Identify the UI thread (see SKILL.md "Identifying the UI Thread" section)
3. Get UI thread tree: `tree --filter-thread=<ui-thread-id> --filter-thread-state=running --min-own-time=1%`

## Top 5 Bottleneck Patterns

### 1. UI Thread Blocking (Synchronous I/O, Locks, Task.Wait)

**Detection:**
```bash
# Check waiting time on UI thread
tree --filter-thread=<ui-thread-id> --filter-thread-state=waiting --min-own-time=5%
```
- UiFreeze intervals in timeline
- UI thread showing high waiting payload in filters
- `Monitor.Enter`, `ManualResetEventSlim.Wait`, `Task.Wait`, `.Result` in tree

**Root cause:** Synchronous I/O, database calls, or `Task.Wait()`/`.Result` on UI thread.

**Fix:** Move all blocking work to background threads; use async/await.

### 2. Layout / Measure Pass Thrashing

**Detection:**
```bash
tree --filter-thread=<ui-thread-id> --filter-thread-state=running --min-own-time=1%
```
- `MeasureOverride`, `ArrangeOverride`, `UpdateLayout`, `InvalidateMeasure` in hot path
- Layout methods consuming >10% of frame time

**Root cause:** Deep visual trees, `Grid` with `Auto` sizing in scrollable lists, excessive property change notifications triggering layout.

**Fix:** Use `VirtualizingStackPanel`, flatten visual trees, batch UI updates.

### 3. Data Binding / ViewModel Overhead

**Detection:**
```bash
tree --filter-thread=<ui-thread-id> --filter-subsystem=<WPF-or-framework> --min-own-time=1%
```
- `PropertyPathWorker`, `BindingExpression.UpdateTarget`, `PropertyChangedCallback` in tree
- High call count on property notification methods

**Root cause:** Complex MultiBinding/Converter chains on large lists, binding to non-INotifyPropertyChanged objects (forces polling).

**Fix:** Simplify bindings, use compiled bindings (Avalonia), reduce converter complexity.

### 4. GC-Induced Freezes

**Detection:**
```bash
timeline --filter-interval=gc,ui-freeze
# Check if GC intervals overlap with UiFreeze intervals

tree --filter-event=gc --filter-thread=<ui-thread-id> --min-own-time=5%
tree --filter-event=memory --min-own-time=5%
```
- BlockingGC notable events correlating with UiFreeze intervals
- High Gen2 GC in timeline

**Root cause:** Heavy allocations causing blocking GC that pauses UI thread.

**Fix:** Reduce allocations on hot paths, use object pools, freeze Freezable objects (WPF).

### 5. Background-to-UI Marshaling Storm

**Detection:**
```bash
tree --filter-thread=<ui-thread-id> --filter-thread-state=running --min-own-time=0.5%
```
- `Dispatcher.Invoke`/`BeginInvoke`/`Post` appearing with very high call count
- Many small dispatches flooding UI thread

**Root cause:** Per-item progress updates, rapid-fire property changes from background threads.

**Fix:** Batch updates, use `DispatcherTimer`, throttle notifications.

## Recommended Command Chains

### Full GUI Analysis Sequence

```bash
# 1. Overview + freeze detection
timeline --filter-interval=ui-freeze,gc

# 2. Identify UI thread
filters  # → find first thread with full-duration payload

# 3. UI thread CPU work
tree --filter-thread=<ui-thread-id> --filter-thread-state=running --min-own-time=0.5%

# 4. UI thread waiting (what blocks it?)
tree --filter-thread=<ui-thread-id> --filter-thread-state=waiting --min-own-time=5%

# 5. Memory perspective (allocation hotspots)
tree --filter-event=memory --min-own-time=5%

# 6. Drill into specific freeze window
tree --time-start=<freeze_start> --time-end=<freeze_end> --filter-thread=<ui-thread-id> --min-own-time=5%

# 7. Line-level detail on hotspots
lines --node=<id>
```

### Quick Freeze Investigation

```bash
timeline --filter-interval=ui-freeze      # Find freeze windows
tree --time-start=X --time-end=Y --filter-thread=<ui-thread-id> --filter-thread-state=running --min-own-time=5%
tree --time-start=X --time-end=Y --filter-thread=<ui-thread-id> --filter-event=gc    # Is GC the cause?
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--filter-thread=<ui-thread-id>` | Isolate UI thread activity |
| `--filter-interval=ui-freeze,gc` | Find freeze locations and GC correlation |
| `--filter-thread-state=running` | See only CPU-active code (not waiting) |
| `--filter-thread-state=waiting` | Find blocking/contention on UI thread |
| `--filter-event=memory` | Find allocation hotspots causing GC pressure |
| `--time-start/--time-end` | Zoom into specific freeze windows |

## Red Flags

- UI thread CPU at 100% for >100ms
- UI thread in `WaitForSingleObject` / `Monitor.Enter` / `Task.Wait`
- Gen2 GC collections during animation/scroll (>10ms pause)
- `Dispatcher.Invoke` appearing hundreds of times per second
- Layout methods (`MeasureOverride`) consuming >10% of time
- UiFreeze count > 0

## Validation Checklist

- [ ] Frame render time <16ms for 60fps target (or <33ms for 30fps)
- [ ] No GC pauses during animations/scrolling
- [ ] UI thread waiting time reduced after fixes
- [ ] UiFreeze interval count decreased or eliminated