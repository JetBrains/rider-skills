# App Type: Background Service / Worker

> Message queue consumers, scheduled jobs, hosted services, long-running daemons — persistent processes.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. Memory Leak (Growing Heap)
  - 2. GC-Induced Latency Spikes
  - 3. Processing Bottleneck (Throughput Limited)
  - 4. Timer / Handle Leak
  - 5. Mixed Sync/Async Contention
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- Long total duration (minutes to hours)
- No UiFreeze intervals
- No HttpRequest intervals (or very few — not primarily a web server)
- Steady-state CPU pattern (not bursty like CLI, not request-driven like server)
- Possibly periodic activity patterns (scheduler)
- Few to moderate threads

## Primary Concern

**Processing consistency**, **memory stability over time**, and **GC impact on latency**.

## Triage Step (What to Check FIRST)

1. Check `timeline` → look for degradation trends (increasing GC, declining throughput)
2. Compare early vs late time windows — is performance stable or degrading?
3. Check GC frequency pattern: `timeline --filter-interval=gc`

## Top 5 Bottleneck Patterns

### 1. Memory Leak (Growing Heap)

**Detection:**
```bash
# Compare early vs late
timeline --filter-interval=gc   # → GC frequency increasing over time?

tree --time-start=0s --time-end=60s --filter-event=memory --min-own-time=5%
tree --time-start=<late_start> --time-end=<late_end> --filter-event=memory --min-own-time=5%
```
- GC frequency increasing over time in timeline heatmap
- Same allocation pattern but more GC in later buckets
- Gen2 GC becoming more frequent

**Root cause:** Event handler subscriptions without unsubscribing, closures capturing objects, static collections growing unbounded, timer/handle leaks.

**Fix:** Unsubscribe events, use `WeakReference`, add cache eviction, dispose timers.

### 2. GC-Induced Latency Spikes

**Detection:**
```bash
timeline --filter-interval=gc
tree --filter-event=gc --filter-gc-gen=2 --min-own-time=5%
tree --filter-event=memory --min-own-time=5%
```
- Periodic spikes in timeline correlating with GC pauses
- Gen2 blocking GC events in notable events
- High allocation rate in processing methods

**Root cause:** Allocations in hot processing path trigger Gen2 GC pauses.

**Fix:** Reduce allocations, use `ObjectPool<T>`, consider Server GC mode.

### 3. Processing Bottleneck (Throughput Limited)

**Detection:**
```bash
tree --filter-thread-state=running --min-own-time=2%
timeline  # → THREADS section shows if processing is spread or concentrated
```
- Processing concentrated on few threads
- Specific methods dominating CPU in main work loop
- Queue depth growing (if monitored externally)

**Root cause:** Processing logic too slow for arrival rate, or single-threaded processing.

**Fix:** Optimize hot methods, parallelize with bounded concurrency, scale out.

### 4. Timer / Handle Leak

**Detection:**
```bash
# Compare allocation patterns at different times
tree --time-start=0s --time-end=60s --filter-event=memory --filter-allocated-type="System.Threading.Timer" --min-own-time=1%
tree --time-start=<late> --time-end=<late+60s> --filter-event=memory --min-own-time=1%
```
- Timer or CancellationTokenSource allocations growing
- New timers created per message without disposal

**Root cause:** Creating `Timer` / `CancellationTokenSource` per message, not disposing.

**Fix:** Reuse timers, dispose with `await using`, pool CancellationTokenSources.

### 5. Mixed Sync/Async Contention

**Detection:**
```bash
timeline --filter-interval=contention
tree --filter-thread-state=waiting --min-own-time=5%
filters  # → check thread count
```
- Contention intervals in timeline
- Threads waiting on locks in tree
- Thread count higher than expected

**Root cause:** `Task.Run` + `.Result` internally, mixing sync and async patterns.

**Fix:** Full async/await, avoid `.Result`/`.Wait()` in async flows.

## Recommended Command Chains

### Full Worker Analysis Sequence

```bash
# 1. Long-term overview (coarse buckets for long durations)
timeline --buckets=20

# 2. Early vs late comparison
timeline --time-start=0s --time-end=60s
timeline --time-start=<near_end-60s> --time-end=<near_end>

# 3. GC trend
timeline --filter-interval=gc

# 4. CPU hotspots
tree --filter-thread-state=running --min-own-time=2%

# 5. Memory hotspots (early)
tree --time-start=0s --time-end=60s --filter-event=memory --min-own-time=5%

# 6. Memory hotspots (late) — compare with early
tree --time-start=<late> --time-end=<late+60s> --filter-event=memory --min-own-time=5%

# 7. Exception patterns
events --event-type=exception --max-events=0
```

### Quick Stability Check

```bash
timeline --filter-interval=gc --buckets=20   # GC frequency over time
tree --filter-event=memory --min-own-time=5%  # What's allocating
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--time-start/--time-end` | Compare early vs late behavior |
| `--filter-interval=gc` | Track GC frequency trends |
| `--filter-event=memory` | Find allocation sources |
| `--filter-event=gc --filter-gc-gen=2` | Gen2 GC impact |
| `--buckets=20` | Coarse overview for long durations |

## Red Flags

- GC frequency increasing over time (memory leak)
- Committed memory growing monotonically
- Gen2 GC becoming more frequent in later buckets
- Processing rate declining as uptime increases
- Thread count growing without bound

## Validation Checklist

- [ ] Memory stabilizes and does not grow over extended runs
- [ ] GC frequency stays constant across early and late periods
- [ ] Processing throughput is consistent over time
- [ ] No resource leaks (timers, handles, connections)