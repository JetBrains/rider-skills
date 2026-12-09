# App Type: Web Server / API Service

> ASP.NET Core, Kestrel, gRPC services, SignalR — request-driven server applications.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. Thread Pool Starvation (Sync-over-Async)
  - 2. N+1 Database Queries
  - 3. Large Object Heap (LOH) Pressure
  - 4. Connection Pool Exhaustion
  - 5. Hot Middleware / Serialization Overhead
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, `timeline`, and `events` output:
- **HttpRequest** interval heatmap present
- **SqlCommand** interval heatmap present
- Many threads (20-100+), most named "CLR Worker" or ".NET ThreadPool"
- Assemblies: `Microsoft.AspNetCore.*`, `Kestrel.*`, `System.Net.*`
- Subsystems: HTTP, SQL, networking namespaces
- Events: HTTP and SQL event types present

## Primary Concern

**Request latency** (p50, p95, p99) and **throughput under load**. Thread pool health is critical.

## Triage Step (What to Check FIRST)

1. Check thread count in `filters` → thread enum. If >3x CPU core count → thread pool starvation suspected
2. Check `timeline --filter-interval=http,sql` for request/query patterns
3. Get thread state breakdown: `filters` → RADIO thread-state → Running vs Waiting ratio

## Top 5 Bottleneck Patterns

### 1. Thread Pool Starvation (Sync-over-Async)

**Detection:**
```bash
filters  # → count threads; if >>3x cores, starvation likely
tree --filter-thread-state=waiting --min-own-time=5%
```
- Many threads (50-200+) but low CPU utilization
- `Task.Wait`, `Task.Result`, `GetAwaiter().GetResult()` in waiting tree
- Thread count climbing over time in timeline

**Root cause:** Blocking calls (`.Wait()`, `.Result`) inside async request handlers block pool threads.

**Fix:** Use async/await end-to-end. Never block in async code.

### 2. N+1 Database Queries

**Detection:**
```bash
events --event-type=sql --max-events=0    # Groups reveal repeated patterns
events --event-type=sql --max-events=50   # Individual query details
```
- SQL event group shows same query pattern repeated 50+ times
- High SQL event count in short time span
- Low individual query time but high aggregate SQL time

**Root cause:** EF Core lazy loading, or manual loops issuing one query per entity.

**Fix:** Use `.Include()` (eager loading), projections with `.Select()`, or batch queries.

### 3. Large Object Heap (LOH) Pressure

**Detection:**
```bash
timeline --filter-interval=gc
tree --filter-event=gc --filter-gc-gen=2 --min-own-time=5%
tree --filter-event=memory --min-own-time=5%
```
- Frequent Gen2 GC collections
- Large `byte[]` or string allocations in memory tree
- GC pause affecting request latency

**Root cause:** Allocating buffers >=85KB (reading entire request bodies, large JSON serialization).

**Fix:** Use `ArrayPool<T>`, streaming serialization, pagination.

### 4. Connection Pool Exhaustion

**Detection:**
```bash
tree --filter-thread-state=waiting --min-own-time=5%
events --event-type=sql --max-events=50    # Check for long waits
```
- Threads waiting on `DbConnection.Open` or `HttpClient.SendAsync`
- `TimeoutException` patterns in exception events
- Long gaps between SQL events

**Root cause:** Not disposing connections, sync-over-async holding connections, pool size too small.

**Fix:** Use `IHttpClientFactory`, `await using` for DbContext, increase pool sizes.

### 5. Hot Middleware / Serialization Overhead

**Detection:**
```bash
tree --filter-thread-state=running --min-own-time=2%
```
- Auth/logging/CORS middleware methods with high own-time per request
- JSON serialization (`System.Text.Json`, `Newtonsoft.Json`) dominating CPU
- Methods running on every request with high aggregate time

**Root cause:** Expensive per-request middleware, large response serialization.

**Fix:** Cache auth results, move expensive middleware later in pipeline, use source-generated serializers.

## Recommended Command Chains

### Full Server Analysis Sequence

```bash
# 1. Overview + request/SQL patterns
timeline --filter-interval=http,sql,gc,contention

# 2. Thread health check
filters  # → thread count, running vs waiting ratio
timeline  # → THREADS section shows per-thread CPU %

# 3. Event analysis
events --event-type=sql --max-events=0     # N+1 detection
events --event-type=http --max-events=0    # Request patterns
events --event-type=exception --max-events=0  # Error patterns

# 4. CPU hotspots
tree --filter-thread-state=running --min-own-time=1%

# 5. Blocking analysis
tree --filter-thread-state=waiting --min-own-time=5%

# 6. Memory pressure
tree --filter-event=memory --min-own-time=5%

# 7. Line-level on suspects
lines --node=<id>
```

### Quick Thread Pool Health Check

```bash
filters       # → count threads in "thread" enum
timeline      # → THREADS section shows per-thread CPU %
tree --filter-thread-state=waiting --min-own-time=5%  # → find blocking calls
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--filter-interval=http,sql` | Request and query timeline patterns |
| `--filter-thread-state=waiting` | Find blocking calls causing starvation |
| `--filter-thread-state=running` | Find CPU-intensive request processing |
| `--event-type=sql --max-events=0` | Detect N+1 query patterns |
| `--event-type=exception` | Find exception-heavy request paths |
| `--filter-event=memory` | Find allocation pressure in request handlers |

## Red Flags

- Thread count >3x CPU core count → thread pool starvation
- Average latency 5x+ worse under load than single-request latency
- Gen2 GC collections every few seconds
- SQL event group showing same query pattern 50+ times
- Exception count >100 per minute in events
- CPU utilization <50% while latency is high → blocking, not CPU-bound

## Validation Checklist

- [ ] Thread count stays stable near CPU core count under load
- [ ] p95 latency within 2x of p50 latency
- [ ] SQL query count per operation reduced to expected minimum
- [ ] No Gen2 GC under normal load
- [ ] No `Task.Wait`/`.Result` in async code paths