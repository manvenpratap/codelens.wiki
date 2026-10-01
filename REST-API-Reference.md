# REST API Reference

All CodeLens data, analysis engines, and background tasks are accessible through an embedded HTTP REST API hosted by Javalin at:

```
http://localhost:7878/api
```

---

## 🧭 API Group Directory

* [1. Scan & Lifecycle Controls](#1-scan--lifecycle-controls)
* [2. Background Process Manager](#2-background-process-manager)
* [3. Codebase Entities (Packages, Types, Methods, Fields)](#3-codebase-entities)
* [4. Graph, Call Chains & Impact Analysis](#4-graph-call-chains--impact-analysis)
* [5. Codebase Intelligence Reports](#5-codebase-intelligence-reports)
* [6. JVM Sentinel & Auto-Recovery](#6-jvm-sentinel--auto-recovery)
* [7. Git Analytics & Churn](#7-git-analytics--churn)
* [8. Scope Management & Boundary Exclusion](#8-scope-management--boundary-exclusion)
* [9. Configuration Management](#9-configuration-management)

---

## 1. Scan & Lifecycle Controls

### Start Full Scan
```http
POST /api/scan
Content-Type: application/json

{
  "sourcePath": "/path/to/project/src",
  "excludePatterns": ["target", "build", ".git"]
}
```

### Start Incremental Delta Scan
```http
POST /api/scan/incremental
Content-Type: application/json

{
  "sourcePath": "/path/to/project/src",
  "excludePatterns": ["target", "build"]
}
```

### Cancel Active Scan
```http
POST /api/scan/cancel
```

### Query Scan Status
```http
GET /api/scan/status
```
**Response Sample**:
```json
{
  "running": false,
  "percentage": 100,
  "phase": "Ready",
  "parsedFiles": 612,
  "totalFiles": 612,
  "typesCount": 450,
  "methodsCount": 6348,
  "fieldsCount": 2187,
  "relationshipsCount": 18450
}
```

### Server Shutdown
```http
POST /api/shutdown
```
Gracefully flushes Lucene index writers, commits H2 database transactions, shuts down thread pools, and terminates the process.

---

## 2. Background Process Manager

### List All Processes & Health Telemetry
```http
GET /api/processes
```
Returns status, stage, progress %, and throughput for all 11 background engines (`scanner`, `delta-scanner`, `call-graph`, `layout-engine`, `module-analyzer`, `lucene-indexer`, `git-analyzer`, `db-watchdog`, `stress-test`, `heap-watchdog`, `reports-generator`).

### Restart / Re-trigger a Process
```http
POST /api/processes/:processId/restart
```

### Terminate / Cancel a Process
```http
POST /api/processes/:processId/kill
```

---

## 3. Codebase Entities

### List Packages
```http
GET /api/packages
```

### List Types in Package
```http
GET /api/packages/:packageFqn/types
```

### Get Type Details
```http
GET /api/types/:typeFqn
```
Returns class definition, modifier flags, LOC, members list (fields and methods), implemented interfaces, and Git author telemetry.

### Get Method Details
```http
GET /api/methods/:methodFqn
```
Returns method parameters, return type, starting/ending line numbers, cyclomatic complexity score, and caller counts.

### Full-Text Search
```http
GET /api/search?q=:query&limit=30
```
Queries the Apache Lucene inverted index across package names, type names, method signatures, and fields.

---

## 4. Graph, Call Chains & Impact Analysis

### Get Method Call Graph
```http
GET /api/methods/:methodFqn/graph?depth=3
```
Returns directed graph payload containing `nodes` and `edges` up to the requested hop depth.

### Upstream Callers
```http
GET /api/methods/:methodFqn/callers?depth=4
```

### Downstream Callees
```http
GET /api/methods/:methodFqn/callees?depth=4
```

### Field Mutation Impact Chain
```http
GET /api/fields/:fieldFqn/impact?depth=2
```
Returns readers, writers, and calling triggers associated with a field.

### Dependency Structure Matrix (DSM)
```http
GET /api/graph/dsm?scope=module|package|class
```

---

## 5. Codebase Intelligence Reports

### Fetch Report Data
```http
GET /api/reports/:reportKey?format=json|html|markdown|csv
```
Supported `:reportKey` values:
* `architecture`
* `change-risk`
* `dead-code`
* `circular-dependencies`
* `archetype-governance`
* `technical-debt`
* `executive-summary`
* `review`
* `metrics`
* `api-catalog`
* `database-access`
* `concurrency-audit`
* `html-snapshot`

### Check Report Status
```http
GET /api/reports/status
```

### Trigger Sequential Regeneration
```http
POST /api/reports/regenerate
```

### Direct Download
```http
GET /api/reports/download?type=:reportKey&format=html|markdown|csv
```

---

## 6. JVM Sentinel & Auto-Recovery

### Query JVM Memory Status
```http
GET /api/jvm/status
```
Returns current heap usage, max heap, memory pool details, garbage collection counts, and circuit breaker status (`CLOSED` vs `OPEN`).

### Trigger Force Recovery
```http
POST /api/jvm/trigger-recovery
```
Evicts soft caches, trims H2 database caches, and requests JVM garbage collection.

### Reset Memory Circuit Breaker
```http
POST /api/jvm/reset-circuit-breaker
```

### Simulate Memory Pressure Spike
```http
POST /api/jvm/simulate-pressure
Content-Type: application/json

{
  "payloadMb": 60
}
```

---

## 7. Git Analytics & Churn

### Repository Commit Summary
```http
GET /api/git/summary
```
Returns top authors leaderboard, commit frequency distribution, and high-churn hotspot files.

### Entity Git Blame History
```http
GET /api/git/meta/:entityFqn
```

---

## 8. Scope Management & Boundary Exclusion

### Exclude Package or Class
```http
POST /api/scope/exclude
Content-Type: application/json

{
  "targetFqn": "com.example.legacy.OldService",
  "scopeType": "CLASS"
}
```

### List Excluded Entities
```http
GET /api/scope/excluded
```

### Restore Excluded Entity
```http
POST /api/scope/restore
Content-Type: application/json

{
  "targetFqn": "com.example.legacy.OldService"
}
```

---

## 9. Configuration Management

### Read Active Config
```http
GET /api/config
```

### Update Config
```http
POST /api/config
Content-Type: application/json

{
  "server.port": 7878,
  "graph.nodeBaseRadius": 18
}
```

### Export Configuration File
```http
GET /api/config/export
```
Downloads the active `codelens.conf` deployment configuration file.
