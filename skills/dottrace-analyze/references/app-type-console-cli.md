# App Type: Console / CLI Tools

> Batch processing, data pipelines, ETL jobs, command-line utilities — run-to-completion programs.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. Single-Threaded Bottleneck (Underparallelized)
  - 2. I/O-Bound Processing
  - 3. Memory Pressure During Large Dataset Processing
  - 4. String Concatenation in Loops
  - 5. JIT / Startup Overhead
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- No UiFreeze intervals (no UI thread)
- No HttpRequest intervals (not a server)
- Relatively few threads or clear worker thread pool
- Short total duration (seconds to minutes for CLI tools)
- CPU utilization pattern: sustained high or phases (startup → process → teardown)
- Possibly FileIO intervals (batch processing reading/writing files)

## Primary Concern

**Total execution time**, **throughput** (items/second), and **memory usage** for large datasets.

## Triage Step (What to Check FIRST)

1. Check `timeline` → identify phases: startup (JIT), main work, teardown
2. Check CPU% pattern: is it maxed out (CPU-bound) or low (I/O-bound)?
3. Check if multiple cores are utilized (CPU% > 100% = multi-core)

## Top 5 Bottleneck Patterns

### 1. Single-Threaded Bottleneck (Underparallelized)

**Detection:**
```bash
timeline   # CPU% never exceeds ~100% (single core)
tree --filter-thread-state=running --min-own-time=2%
```
- CPU ~100% (one core max) while other cores idle
- One dominant thread doing all the work
- `Parallel.ForEach` or `PLINQ` not used

**Root cause:** Sequential processing of parallelizable work.

**Fix:** `Parallel.ForEach`, `Parallel.ForEachAsync`, `Channel<T>` for producer-consumer.

### 2. I/O-Bound Processing

**Detection:**
```bash
timeline --filter-interval=fileio,sql
filters   # → check running vs waiting ratio (waiting >> running)
tree --filter-event=fileio --min-own-time=5%
```
- Low CPU utilization (<30%) throughout
- High FileIO interval activity
- Wall time >> CPU time
- Large waiting payload in filters

**Root cause:** Sequential file reads, unbuffered I/O, one-at-a-time network calls.

**Fix:** `BufferedStream`, `File.ReadAllLinesAsync`, batch I/O, `System.IO.Pipelines`.

### 3. Memory Pressure During Large Dataset Processing

**Detection:**
```bash
timeline --filter-interval=gc
tree --filter-event=memory --min-own-time=5%
filters  # → check memory allocation total and GC time
```
- Growing GC frequency over processing duration
- Frequent Gen2 collections
- Memory allocation total very high relative to data size

**Root cause:** Materializing entire datasets into `List<T>`, not streaming.

**Fix:** Stream with `IEnumerable<T>` / `IAsyncEnumerable<T>`, use `Span<T>`, process in batches.

### 4. String Concatenation in Loops

**Detection:**
```bash
tree --filter-event=memory --min-own-time=5%
# → System.String dominating allocations

tree --filter-thread-state=running --min-own-time=2%
# → String.Concat / op_Addition in hot path
```
- `System.String` as top allocated type
- `String.Concat` or `String.+` with very high call count
- O(n²) allocation pattern

**Root cause:** Building output/results by concatenating strings in tight loops.

**Fix:** `StringBuilder`, `string.Join`, `Span<char>`, `StringWriter`.

### 5. JIT / Startup Overhead

**Detection:**
```bash
timeline --filter-interval=jitting
tree --time-start=0s --time-end=5s --filter-event=jit --min-own-time=1%
```
- Jitting interval heatmap shows significant activity in first buckets
- First-run 3-5x slower than subsequent
- Many methods compiled once then never again

**Root cause:** JIT compilation of code paths executed only once dominates short-lived tool runtime.

**Fix:** ReadyToRun (R2R), NativeAOT, trimming unused assemblies.

## Recommended Command Chains

### Full CLI Tool Analysis Sequence

```bash
# 1. Overview + phase identification
timeline

# 2. Identify phases (startup, work, teardown)
tree --time-start=0s --time-end=5s --min-own-time=2%    # Startup
tree --time-start=5s --time-end=<end-5s> --min-own-time=1%  # Main work

# 3. CPU hotspots in main work phase
tree --filter-thread-state=running --min-own-time=1%

# 4. Check parallelism
timeline  # → THREADS section shows active threads and CPU distribution

# 5. I/O analysis (if CPU is low)
timeline --filter-interval=fileio,sql
tree --filter-event=fileio --min-own-time=5%

# 6. Memory analysis
tree --filter-event=memory --min-own-time=5%

# 7. Line-level on hotspots
lines --node=<id>
```

### Quick Throughput Analysis

```bash
timeline                          # CPU% pattern → bound type
tree --min-own-time=2%            # Top consumers
tree --filter-event=memory --min-own-time=5%  # Allocation hotspots
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--time-start/--time-end` | Isolate phases (startup vs main work vs teardown) |
| `--filter-event=fileio` | Find I/O bottlenecks |
| `--filter-event=memory` | Find allocation hotspots |
| `--filter-interval=jitting` | Quantify JIT overhead |
| `--filter-thread-state=running` | CPU-active work only |

## Red Flags

- CPU utilization <50% for CPU-bound work → underparallelized or I/O-bound
- Wall-clock time >> CPU time → I/O bottleneck
- Working set >2x input data size → unnecessary materialization
- Gen0 GC thousands of times in seconds → allocation pressure
- JIT time >30% of total startup → needs R2R/NativeAOT

## Validation Checklist

- [ ] Throughput (items/second) improved after changes
- [ ] Memory stays bounded regardless of input size
- [ ] CPU utilization near 100% × core count for CPU-bound work
- [ ] No excessive GC during steady-state processing