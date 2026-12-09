# App Type: Startup-Heavy Application

> Apps where cold start time matters: serverless functions, containers, CLIs, desktop apps with slow launch.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. JIT Compilation Overhead
  - 2. Assembly Loading Chains
  - 3. Static Constructor Chains
  - 4. DI Container Bootstrap
  - 5. Configuration Loading
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, and `timeline` output:
- **Jitting** interval heatmap with high activity in early buckets
- CPU spike at start, then settling to steady state or idle
- Timeline showing distinct phases: JIT burst → initialization → main work
- Short total duration where startup is a significant fraction
- FileIO activity at start (config loading, assembly loading)

## Primary Concern

**Time-to-first-meaningful-work** — how long until the app starts responding / processing.

## Triage Step (What to Check FIRST)

1. Check `timeline --filter-interval=jitting` → quantify JIT overhead in startup phase
2. Get startup tree: `tree --time-start=0s --time-end=<startup_end> --min-own-time=2%`
3. Check if JIT time is >30% of startup → R2R/NativeAOT candidate

## Top 5 Bottleneck Patterns

### 1. JIT Compilation Overhead

**Detection:**
```bash
timeline --filter-interval=jitting
tree --time-start=0s --time-end=10s --filter-event=jit --min-own-time=1%
```
- Jitting interval dominates first seconds
- JIT time >30% of total startup
- Many methods compiled once then never again

**Root cause:** .NET JIT compiles on first invocation. Complex type hierarchies amplify this.

**Fix:** ReadyToRun (R2R) pre-compilation, NativeAOT, assembly trimming.

### 2. Assembly Loading Chains

**Detection:**
```bash
tree --time-start=0s --time-end=5s --min-own-time=1%
# → Look for Assembly.Load, AssemblyLoadContext methods
```
- Deep dependency graph → hundreds of assemblies loaded before any app code
- `Assembly.Load` / `AssemblyLoadContext` in startup tree with high time
- File I/O for assembly loading

**Root cause:** Transitive NuGet dependencies, large framework surface area.

**Fix:** Trim unused assemblies, lazy-load optional modules, single-file publish.

### 3. Static Constructor Chains

**Detection:**
```bash
tree --time-start=0s --time-end=10s --min-own-time=0.5%
# → Look for .cctor (static constructor) methods
```
- `cctor` methods with high own-time in startup tree
- Cascading initialization (one static constructor triggers others)
- Complex object graph initialization in static fields

**Root cause:** Static constructors execute on first type access, can trigger cascading init.

**Fix:** `Lazy<T>`, defer initialization to first use, break up static initialization.

### 4. DI Container Bootstrap

**Detection:**
```bash
tree --time-start=0s --time-end=10s --min-own-time=1%
# → Look for ContainerBuilder.Build, BuildServiceProvider, assembly scanning
```
- `ContainerBuilder.Build()` or `ServiceCollection.BuildServiceProvider()` taking >500ms
- Assembly scanning for registrations
- Eager singleton resolution during startup

**Root cause:** Complex DI with assembly scanning, many eager singletons.

**Fix:** Explicit registration, defer singleton creation, compile-time DI source generators.

### 5. Configuration Loading

**Detection:**
```bash
tree --time-start=0s --time-end=5s --filter-event=fileio --min-own-time=5%
timeline --time-start=0s --time-end=10s --filter-interval=fileio,http
```
- Network calls during startup (remote config, Azure Key Vault)
- Many small config file reads
- HTTP intervals in early timeline buckets

**Root cause:** Multiple config sources, remote config services, schema validation.

**Fix:** Cache configs locally, use local fallbacks, defer non-critical config, pre-validate at build.

## Recommended Command Chains

### Full Startup Analysis Sequence

```bash
# 1. Phase identification
timeline --filter-interval=jitting,fileio

# 2. JIT quantification
tree --time-start=0s --time-end=10s --filter-event=jit --min-own-time=1%

# 3. Startup call tree (wall clock, includes I/O waits)
tree --time-start=0s --time-end=<startup_end> --min-own-time=1%

# 4. Assembly loading
tree --time-start=0s --time-end=5s --filter-event=fileio --min-own-time=2%

# 5. Memory during startup (DI container, caches)
tree --time-start=0s --time-end=<startup_end> --filter-event=memory --min-own-time=5%

# 6. Compare cold vs warm (if snapshot covers both)
tree --time-start=0s --time-end=10s --min-own-time=2%     # First invocation
tree --time-start=<second_start> --time-end=<second_end> --min-own-time=2%  # Subsequent
```

### Quick Startup Assessment

```bash
timeline --filter-interval=jitting
tree --time-start=0s --time-end=10s --min-own-time=2%
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--filter-interval=jitting` | JIT overhead quantification |
| `--filter-interval=fileio` | Assembly/config loading |
| `--time-start=0s --time-end=<startup>` | Isolate startup phase |
| `--filter-event=jit` | JIT-specific tree view |
| `--filter-event=fileio` | File loading tree |

## Red Flags

- JIT time >30% of startup → needs R2R/NativeAOT
- Hundreds of assemblies loaded → over-dependency
- Static constructors (`cctor`) with >100ms own time
- Network calls blocking startup (remote config)
- Startup >2-3 seconds for a CLI tool

## Validation Checklist

- [ ] Cold start time measured and improved
- [ ] JIT time reduced (compare with R2R build)
- [ ] No network calls blocking startup path
- [ ] Static initializer chain depth reduced
- [ ] DI container build time <500ms