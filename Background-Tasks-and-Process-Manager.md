# Background Tasks & Process Manager

The **Background Tasks & Process Manager** (accessible via the **`Tasks`** button in the top header or `POST /api/processes`) provides complete operational visibility and lifecycle control over all asynchronous engines running inside CodeLens.

---

## 🧭 The 11 Subsystem Engines

CodeLens partitions background work into **11 specialized background engines**, each reporting live lifecycle states, processing throughput, execution stages, and health metrics:

```
┌────────────────────────────────────────────────────────────────────────┐
│               CODELENS BACKGROUND TASK PROCESS HUB                     │
├─────────────────────┬───────────────────┬──────────────┬───────────────┤
│ Process ID          │ Engine Name       │ Status       │ Action        │
├─────────────────────┼───────────────────┼──────────────┼───────────────┤
│ scanner             │ AST Parser        │ COMPLETE     │ [Restart]     │
│ delta-scanner       │ Delta File Watcher│ IDLE         │ [Scan Delta]  │
│ call-graph          │ Topology Engine   │ COMPLETE     │ [Rebuild]     │
│ layout-engine       │ Sunflower Layout  │ COMPLETE     │ [Precompute]  │
│ module-analyzer     │ Module Touchpoint │ COMPLETE     │ [Recompute]   │
│ lucene-indexer      │ Full-Text Index   │ COMPLETE     │ [Re-index]    │
│ git-analyzer        │ Git Churn Engine  │ IDLE         │ [Analyze]     │
│ db-watchdog         │ HikariCP Sentinel │ IDLE         │ [Check Health]│
│ stress-test         │ Capacity Runner   │ IDLE         │ [Run Test]    │
│ heap-watchdog       │ Memory Sentinel   │ ACTIVE       │ [Force GC]    │
│ reports-generator   │ 13 Intelligence   │ IDLE         │ [Regenerate]  │
└─────────────────────┴───────────────────┴──────────────┴───────────────┘
```

### Detailed Engine Specifications:

#### 1. Source Code Scanner (`scanner`)
* **Role**: Parallel AST parser and bulk entity ingestion pipeline.
* **Responsibilities**: Traverses directory trees, parses `.java` source files via JavaParser, and performs batch relational ingestion into H2 (types, methods, fields, relationships).
* **Telemetry**: Files processed/sec, current file, percentage complete, parse error count.
* **Control**: Cancel active scan, or restart a full codebase scan.

#### 2. Delta Change Scanner (`delta-scanner`)
* **Role**: Incremental file system watcher and delta patch engine.
* **Responsibilities**: Compares file sizes and last-modified timestamps against database records to detect new, modified, or deleted files. Purges stale records and performs fast incremental merge insertions.
* **Telemetry**: Detected changes (New, Modified, Deleted), delta duration.
* **Control**: Trigger incremental scan.

#### 3. Call Graph & Topology Engine (`call-graph`)
* **Role**: In-memory JGraphT directed topology and call graph engine.
* **Responsibilities**: Resolves method invocations, builds vertex sets and directed edges, and maintains field mutation impact lookup caches.
* **Telemetry**: Vertex count, edge count, unique fields, rebuild latency.
* **Control**: Force in-memory graph rebuild from database.

#### 4. Sunflower Layout Precomputer (`layout-engine`)
* **Role**: Sunflower spiral coordinate and 2D clustering layout engine.
* **Responsibilities**: Precomputes spatial coordinates for package clusters and method spirals so switching between views incurs zero layout calculation lag.
* **Telemetry**: Precomputed node coordinates, layout cache status.
* **Control**: Recompute and warm layout caches.

#### 5. Module Dependency & Touchpoint Engine (`module-analyzer`)
* **Role**: Cross-module architectural touchpoint and coupling analyzer.
* **Responsibilities**: Analyzes inter-module call patterns, calculates afferent/efferent coupling between modules, and generates the module overview quotient graph.
* **Telemetry**: Module count, coupling matrix size.
* **Control**: Trigger full module coupling recomputation.

#### 6. Lucene Full-Text Search Indexer (`lucene-indexer`)
* **Role**: High-speed inverted indexer for classes, methods, and fields.
* **Responsibilities**: Manages Apache Lucene 9.10 shards, commits index segments, and exposes search through thread-safe `SearcherManager`.
* **Telemetry**: Total indexed document count (`luceneService.getDocumentCount()`).
* **Control**: Perform full Lucene re-indexing pass across all entities.

#### 7. Git Churn & Hotspot Analyzer (`git-analyzer`)
* **Role**: Git commit history and author churn correlator.
* **Responsibilities**: Scans `.git` logs via JGit, computes commit frequencies, identifies top contributors, and calculates Behavioral Hotspot risk formulas.
* **Telemetry**: Commits parsed, hot files identified.
* **Control**: Trigger deep Git log analysis.

#### 8. Database Connection Watchdog (`db-watchdog`)
* **Role**: HikariCP connection pool sentinel and leak detector.
* **Responsibilities**: Monitors active/idle connection counts, detects unclosed connection leases older than 10 seconds, and executes automatic recovery.
* **Telemetry**: Active connections, idle connections, pool latency, pending threads.
* **Control**: Run database integrity and health check pass.

#### 9. Scale & Stress Test Runner (`stress-test`)
* **Role**: High-throughput benchmark and capacity simulator.
* **Responsibilities**: Executes synthetic concurrent load tests across the H2 storage layer and graph query engines to verify stability under heavy concurrency.
* **Telemetry**: Operations/sec, average query latency, test phase.
* **Control**: Run benchmark suite.

#### 10. Heap Auto-Recovery Watchdog (`heap-watchdog`)
* **Role**: JVM memory monitor, cache eviction sentinel, and circuit breaker.
* **Responsibilities**: Monitors JVM heap pools every 3 seconds and responds to JMX memory threshold notifications. Evicts caches at 85% utilization and trips circuit breakers at 92% to prevent `OutOfMemoryError`.
* **Telemetry**: Current heap MB, max heap MB, usage percentage, circuit breaker state (`CLOSED` / `OPEN`), incident history.
* **Control**: Trigger immediate force recovery pass, reset circuit breaker, or simulate memory pressure test.

#### 11. Intelligence Reports Generator (`reports-generator`)
* **Role**: Precomputer for all 13 architecture, risk, and compliance reports.
* **Responsibilities**: Executes sequential computation of all 13 reports, generating 57 disk-cached artifacts (HTML, Markdown, CSV, JSON).
* **Telemetry**: Precomputation phase, percentage complete, cached artifacts count.
* **Control**: Trigger full sequential reports regeneration.

---

## 📊 Process Telemetry & Lifecycle REST APIs

### 1. List All Processes
```http
GET /api/processes
```
**Response Sample**:
```json
{
  "processes": [
    {
      "id": "scanner",
      "name": "Source Code Scanner",
      "status": "COMPLETE",
      "stage": "Ready",
      "progress": 100,
      "throughput": "320 files/sec"
    },
    {
      "id": "heap-watchdog",
      "name": "Heap Auto-Recovery Watchdog",
      "status": "ACTIVE",
      "stage": "Monitoring",
      "progress": 28,
      "throughput": "Heap: 142 MB / 512 MB (28%)"
    }
  ]
}
```

### 2. Restart a Background Process
```http
POST /api/processes/:id/restart
```
Supported IDs:
* `scanner`
* `delta-scanner`
* `call-graph`
* `layout-engine`
* `module-analyzer`
* `lucene-indexer`
* `git-analyzer`
* `db-watchdog`
* `stress-test`
* `reports-generator`

### 3. Terminate / Cancel a Running Process
```http
POST /api/processes/:id/kill
```
Immediately requests cooperative cancellation of an active task (such as a running scan or stress test).

---

## 📜 Standardized Process Log Banners

All background engines emit decorative ASCII banners to the terminal log when starting or completing significant operations:

```text
╔════════════════════════════════════════════════════════════════════════════════════╗
║ CODELENS BACKGROUND PROCESS GRAPH_BUILD_STARTED                                    ║
║ Process:   Call Graph & Topology Engine                                            ║
║ Target:    /path/to/project                                                        ║
║ Details:   Building in-memory call graph from database (6348 methods)              ║
║ Timestamp: 2026-10-01 22:19:00.398                            Memory: 35MB / 512MB ║
╚════════════════════════════════════════════════════════════════════════════════════╝
...
╔════════════════════════════════════════════════════════════════════════════════════╗
║ CODELENS BACKGROUND PROCESS GRAPH_BUILD_COMPLETED                                  ║
║ Process:   Call Graph & Topology Engine                                            ║
║ Target:    /path/to/project                                                        ║
║ Details:   Rebuilt 6,353 vertices and 5,694 call edges                             ║
║ Timestamp: 2026-10-01 22:19:00.519                            Memory: 89MB / 512MB ║
╚════════════════════════════════════════════════════════════════════════════════════╝
```
