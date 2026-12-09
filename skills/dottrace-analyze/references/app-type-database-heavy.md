# App Type: Database-Heavy Application

> ORM-driven apps, reporting tools, ETL with DB, CRUD services — where database is the primary bottleneck vector.

## Contents

- Detection Signals in Snapshot
- Primary Concern
- Triage Step (What to Check FIRST)
- Top 5 Bottleneck Patterns
  - 1. N+1 Query Problem
  - 2. Slow Individual Queries
  - 3. Cartesian Explosion (Multiple Includes)
  - 4. Connection Pool Exhaustion
  - 5. Over-Fetching (SELECT *)
- Recommended Command Chains
- Key Filters for This App Type
- Red Flags
- Validation Checklist

## Detection Signals in Snapshot

Look for these in `info`, `filters`, `timeline`, and `events` output:
- **SqlCommand** interval heatmap present with high count
- SQL event type in event summaries (count > 50)
- Assemblies: `Microsoft.EntityFrameworkCore.*`, `Npgsql.*`, `Microsoft.Data.SqlClient.*`, `Dapper.*`
- Subsystems: database/SQL namespaces visible
- Threads showing waiting time on DB connection methods
- May or may not have HttpRequest (could be server or batch job)

## Primary Concern

**Query count**, **query duration**, and **connection pool health**.

## Triage Step (What to Check FIRST)

1. Check `events --event-type=sql --max-events=0` → grouping reveals N+1 immediately
2. Check `timeline --filter-interval=sql` → SQL activity distribution over time
3. Get SQL event count — if >10 per logical operation, investigate

## Top 5 Bottleneck Patterns

### 1. N+1 Query Problem

**Detection:**
```bash
events --event-type=sql --max-events=0
# → Same query pattern repeated 50+ times in groups
```
- SQL event group shows same parameterized query repeated many times
- Each query fast individually but aggregate time is large
- Pattern: 1 initial query + N follow-up queries per entity

**Root cause:** EF Core lazy loading, or manual loops issuing one query per entity.

**Fix:** `.Include()` (eager loading), projections with `.Select()`, batch queries.

### 2. Slow Individual Queries

**Detection:**
```bash
events --event-type=sql --max-events=50
# → Sort mentally by duration; look for queries >100ms
```
- Individual SQL events with duration >100ms
- Missing indexes (full table scans)
- Complex joins or subqueries

**Root cause:** Missing indexes, non-sargable predicates, cartesian explosions.

**Fix:** Add composite indexes, analyze query plans (`EXPLAIN`), optimize query structure.

### 3. Cartesian Explosion (Multiple Includes)

**Detection:**
```bash
events --event-type=sql --max-events=20
# → Look for queries returning vastly more rows than expected
tree --filter-thread-state=running --min-own-time=2%
# → Heavy deserialization/materialization methods
```
- Join query returning `blogs * posts * comments` rows
- High memory allocation in EF materialization
- EF Core methods like `MaterializeEntity` in hot path

**Root cause:** Multiple `.Include()` on one-to-many relationships multiply rows.

**Fix:** Use `.AsSplitQuery()`, separate queries per relationship.

### 4. Connection Pool Exhaustion

**Detection:**
```bash
tree --filter-thread-state=waiting --min-own-time=5%
# → Look for DbConnection.Open or pool wait methods

events --event-type=exception --max-events=0
# → Look for TimeoutException groups
```
- Threads waiting on `DbConnection.Open` or connection pool
- `TimeoutException` in exception events
- Connection count growing (if externally monitored)

**Root cause:** Not disposing connections, sync-over-async holding connections, pool too small.

**Fix:** `await using` for DbContext, increase pool size, avoid holding connections across await.

### 5. Over-Fetching (SELECT *)

**Detection:**
```bash
events --event-type=sql --max-events=30
# → Check SQL text for SELECT with many columns

tree --filter-event=memory --min-own-time=5%
# → Large allocation in entity materialization
```
- SQL queries selecting all columns when only 1-2 needed
- High memory allocation in deserialization
- Large objects created and mostly unused

**Root cause:** Loading full entities when only a few fields are needed.

**Fix:** Projections (`.Select(x => new { x.Id, x.Name })`), `.AsNoTracking()` for read-only.

## Recommended Command Chains

### Full Database Analysis Sequence

```bash
# 1. SQL activity overview
timeline --filter-interval=sql
events --event-type=sql --max-events=0    # N+1 detection via groups

# 2. Individual query details
events --event-type=sql --max-events=50

# 3. Connection / blocking analysis
tree --filter-thread-state=waiting --min-own-time=5%

# 4. CPU hotspots (serialization, materialization)
tree --filter-thread-state=running --min-own-time=2%

# 5. Memory (entity materialization overhead)
tree --filter-event=memory --min-own-time=5%

# 6. Exception patterns (timeouts, connection errors)
events --event-type=exception --max-events=0

# 7. Line-level on suspects
lines --node=<id>
```

### Quick N+1 Detection

```bash
events --event-type=sql --max-events=0    # Group count reveals patterns
timeline --filter-interval=sql            # Activity distribution
```

## Key Filters for This App Type

| Filter | Purpose |
|--------|---------|
| `--event-type=sql --max-events=0` | N+1 detection via query grouping |
| `--filter-interval=sql` | SQL activity timeline |
| `--filter-thread-state=waiting` | Connection pool / lock waits |
| `--filter-event=memory` | Entity materialization overhead |
| `--event-type=exception` | Timeout / connection errors |

## Red Flags

- SQL event group showing same query 50+ times → N+1
- Any individual query >100ms → missing index
- `DbConnection.Open` in waiting tree → pool exhaustion
- `TimeoutException` in exception events → pool or lock issue
- More than ~10 SQL roundtrips per logical operation

## Validation Checklist

- [ ] Total SQL roundtrips per operation at expected minimum
- [ ] No individual query >100ms (for OLTP)
- [ ] Connection pool not exhausted under load
- [ ] No N+1 patterns in query grouping
- [ ] Entity materialization memory reasonable