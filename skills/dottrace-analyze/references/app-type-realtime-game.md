# App Type: Real-time / Game Application

> Unity, Unreal (.NET), MonoGame, custom engines — frame-budget-constrained applications.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. GC-Induced Frame Drops
  - 2. Per-Frame Allocation Hotspots
  - 3. Expensive Per-Frame Computation
  - 4. Frame Time Variance (Spikes)
  - 5. Render/Physics/Logic Not Separated
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- Assemblies: `UnityEngine.*`, `Unity.*`, `MonoGame.*`
- Very regular CPU pattern in timeline (periodic per-frame work)
- Short snapshot duration with high activity density
- Thread names related to rendering, physics, audio
- Periodic GC pauses visible in timeline
- No HTTP/SQL intervals (typically)

## Primary Concern

**Frame time budget** — 16.67ms for 60fps, 33.33ms for 30fps. Frame time variance matters more than average.

## Triage Step (What to Check FIRST)

1. Check `timeline` with high bucket resolution → look for spike frames
2. Check `timeline --filter-interval=gc` → do GC pauses align with spikes?
3. Get the main/render thread tree during spike windows

## Top 5 Bottleneck Patterns

### 1. GC-Induced Frame Drops

**Detection:**
```bash
timeline --filter-interval=gc
# → Do GC intervals align with CPU dips or spikes?

tree --filter-event=gc --min-own-time=5%
tree --filter-event=memory --min-own-time=5%
```
- GC pauses (especially Gen1/Gen2) during gameplay frames
- Regular frame time with periodic spikes matching GC events
- High allocation rate in per-frame methods

**Root cause:** Allocations in Update/Tick loop triggering GC.

**Fix:** Eliminate allocations on hot paths, use object pools, pre-allocate buffers, `stackalloc`/`Span<T>`.

### 2. Per-Frame Allocation Hotspots

**Detection:**
```bash
tree --filter-event=memory --min-own-time=2%
# → Look for methods in update/render loop

# Zoom into a specific frame window
tree --time-start=X --time-end=Y --filter-event=memory --min-own-time=1%
```
- Compiler-generated closures (`<>c__DisplayClass`) in allocations
- `foreach` on non-array collections (enumerator allocation in older Unity)
- String operations, LINQ queries in per-frame code

**Root cause:** Any allocation in the per-frame update loop accelerates GC.

**Fix:** Make hot paths allocation-free, use struct enumerators, avoid LINQ/string ops in update.

### 3. Expensive Per-Frame Computation

**Detection:**
```bash
# Zoom into a representative frame
tree --time-start=X --time-end=Y --filter-thread-state=running --min-own-time=5%
```
- Single method consuming >30% of frame budget
- Physics, AI, or pathfinding methods dominating
- Unoptimized algorithms in tight loops

**Root cause:** Heavy computation not optimized for frame budget.

**Fix:** Spread across frames, use LOD-based computation, optimize algorithms, use jobs/threads.

### 4. Frame Time Variance (Spikes)

**Detection:**
```bash
timeline --buckets=100    # Fine-grained view
# → Look for isolated high-CPU buckets amid normal ones
```
- Average frame time acceptable but periodic spikes to 3x+ normal
- Worse player experience than consistently slower framerate
- Spikes from asset loading, physics broad-phase, or GC

**Root cause:** Usually GC, synchronous asset loading, or periodic recalculation.

**Fix:** Async asset loading, spread expensive operations across frames, reduce GC triggers.

### 5. Render/Physics/Logic Not Separated

**Detection:**
```bash
timeline  # → THREADS section shows per-thread running time and distribution
tree --filter-thread=<main-thread-id> --filter-thread-state=running --min-own-time=2%
# → Physics, rendering, AND logic all on same thread?
```
- One thread doing rendering, physics, AND game logic
- GPU underutilized while CPU bottlenecked on main thread
- No parallel work distribution

**Root cause:** Everything on main thread instead of using job system.

**Fix:** Separate into phases/threads, use Unity Job System or engine task graph.

## Recommended Command Chains

### Full Game Analysis Sequence

```bash
# 1. Frame-level overview
timeline --buckets=100

# 2. GC correlation
timeline --filter-interval=gc

# 3. Per-frame allocation analysis
tree --filter-event=memory --min-own-time=2%

# 4. CPU hotspots in main thread
tree --filter-thread=<main-thread-id> --filter-thread-state=running --min-own-time=2%

# 5. Spike frame analysis (zoom into a spike)
tree --time-start=<spike> --time-end=<spike+33ms> --min-own-time=5%

# 6. Line-level on hottest methods
lines --node=<id>
```

### Quick Frame Budget Check

```bash
timeline --filter-interval=gc --buckets=100
tree --filter-event=memory --min-own-time=5%    # Allocation hotspots
tree --filter-thread-state=running --min-own-time=5%  # CPU hotspots
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--filter-interval=gc` | GC-frame drop correlation |
| `--filter-event=memory` | Per-frame allocation sources |
| `--time-start/--time-end` | Zoom into specific frames/spikes |
| `--filter-thread=<main-thread-id>` | Isolate main/render thread |
| `--buckets=100` | Fine-grained frame resolution |

## Red Flags

- GC collections more than once per second during gameplay
- Any allocation in per-frame update loop
- Frame time variance (max/min) > 3x
- Single method using >50% of frame budget
- Main thread doing physics + rendering + logic (no parallelism)

## Validation Checklist

- [ ] 99th percentile frame time within budget (16ms or 33ms)
- [ ] Zero allocations in per-frame update loop
- [ ] GC collections limited to loading screens / scene transitions
- [ ] Frame time variance (max/min) < 2x during gameplay