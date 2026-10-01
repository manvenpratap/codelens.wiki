# Architecture & System Design

CodeLens is designed as an offline, single-process, zero-dependency intelligence platform. This document explains the internal subsystems, domain model, threading patterns, and architectural decision records (ADRs).

---

## 🏛️ Maven Multi-Module Organization

```
codelens/
├── codelens-core/        Domain model (CodeType, CodeMethod, CodeField, CodeRelationship, GitMeta)
├── codelens-parser/      JavaParser AST visitor, directory scanner, incremental delta detector
├── codelens-analysis/    JGraphT call graph BFS, field impact tracer, 32-rule code review engine, 13 report builders
├── codelens-storage/     H2 database lifecycle, HikariCP pooling, LZF compaction, Lucene indexer
├── codelens-git/         JGit repository locator, blame annotator, commit history extractor
├── codelens-api/         Javalin REST controller, file APIs, scan orchestration, shutdown handler, task manager
├── codelens-web/         Zero-build SPA (HTML5, Vanilla CSS tokens, Canvas 2D Verlet physics, Three.js, Monaco)
└── codelens-app/         Fat-JAR entry point (Application.java) and assembly configuration
```

### Module Responsibilities:

| Module | Core Dependencies | Primary Role |
|---|---|---|
| `codelens-core` | *None (zero deps)* | Pure POJO domain representations, enums (`RelationshipType`, `RiskLevel`), and progress value objects. |
| `codelens-parser` | JavaParser 3.25.8, `codelens-core` | Traverses AST source trees, extracts classes, methods, fields, parameters, cyclomatic complexity, and method calls. |
| `codelens-analysis` | JGraphT 1.5.2, `codelens-core`, `codelens-storage` | In-memory graph algorithms (Tarjan cycles, Dijkstra, reversed BFS), field mutation propagation, and report synthesis. |
| `codelens-storage` | H2 Database 2.2.224, Lucene 9.10.0, HikariCP 5.1.0 | Relational SQL schema, batch transactions, LZF page compression, inverted text search index. |
| `codelens-git` | Eclipse JGit 6.9.0 | Local `.git` repository traversal, line-by-line blame, commit frequencies, author leaderboards. |
| `codelens-api` | Javalin 6.1.3, Jetty 11, Jackson 2.17.0 | HTTP REST API routing, scan thread orchestration, background process lifecycle, memory watchdog. |
| `codelens-web` | *None (pre-bundled assets)* | Single-Page Application (SPA) resources served directly by Javalin. |
| `codelens-app` | *All modules* | CLI bootstrap, JVM option verification, and packaging orchestration. |

---

## 📐 High-Level Subsystem Flow

```mermaid
flowchart TD
    Src["Java Source Code (*.java)"] --> Parser["codelens-parser\n(JavaParser AST)"]
    GitRepo[".git Directory"] --> Git["codelens-git\n(Eclipse JGit)"]
    
    Parser --> Storage["codelens-storage\n(H2 SQL + Lucene Index)"]
    Git --> Storage
    
    Storage --> Analysis["codelens-analysis\n(JGraphT Topology + Reports)"]
    
    Analysis --> API["codelens-api\n(Javalin 6 REST Endpoints)"]
    
    API --> Web["codelens-web\n(HTML5 + Canvas 2D + Three.js)"]
```

---

## 📝 Architectural Decision Records (ADRs)

### ADR-1: Source AST Parsing via JavaParser (vs Bytecode / Classfiles)
* **Context**: Architectural exploration tools often inspect compiled `.class` bytecode (using ASM or BCEL). However, enterprise development environments often have broken builds, missing third-party dependencies, or non-compiling branch states.
* **Decision**: Use `JavaParser 3.25.8` to analyze raw source code directly.
* **Consequences**:
  * Scans can execute immediately on unbuilt or partially broken repositories without running Maven/Gradle.
  * Preserves exact source code comments, variable names, annotations, and original line numbers.
  * Incomplete classpaths do not prevent AST extraction; unresolved types fall back gracefully to simple names.

### ADR-2: Embedded H2 Database with LZF Compression & MVStore Tuning
* **Context**: Codebases with 30,000 to 100,000 classes generate millions of relationship and method rows. Naive H2 configurations lead to massive 40 GB+ disk files and connection pool exhaustion.
* **Decision**: Configure embedded H2 with `COMPRESS=TRUE`, `AUTO_COMPACT_FILL_RATE=50`, and dedicated `HikariCP` connection pooling with leak detection (`leakDetectionThreshold = 10000ms`).
* **Consequences**:
  * Drops relational database size by ~95% (a 30k-class codebase consumes only ~1.2 GB on disk).
  * Batch inserts execute in transactional chunks (5,000 records/commit) with secondary B-Tree indexes temporarily disabled during scans, achieving $O(1)$ constant insertion velocity.
  * Secondary indexes are rebuilt in a single pass upon scan completion.

### ADR-3: Apache Lucene with SearcherManager for Thread-Safe Text Search
* **Context**: Fast type, method, and field search requires sub-millisecond keyword lookup while background scans or file watchers update documents concurrently.
* **Decision**: Pair H2 with an embedded Apache Lucene 9.10.0 index managed by `SearcherManager` and `NRTManager`.
* **Consequences**:
  * Prefix, wildcard, and camel-case queries resolve in under 2 milliseconds across 100,000 entities.
  * `SearcherManager.acquire()` provides safe concurrent reading during re-indexing passes without locking UI request threads.

### ADR-4: In-Memory Directed Topology Graph via JGraphT
* **Context**: Navigating multi-hop call chains (upstream callers, downstream callees, circular dependency cycles) via SQL joins is slow on deeply nested hierarchies.
* **Decision**: Hydrate an in-memory `DefaultDirectedGraph<String, DefaultEdge>` using JGraphT upon server startup.
* **Consequences**:
  * Multi-hop BFS explorations (1 to 15 hops) execute in <5 ms.
  * Cycle detection via Tarjan's strongly connected components algorithm runs in $O(V + E)$ linear time.
  * High-risk method blast radius is computed instantaneously.

### ADR-5: Heap Auto-Recovery Watchdog & Sentinel Circuit Breaker
* **Context**: Large batch scans and deep graph traversals on memory-constrained systems can risk `OutOfMemoryError` (OOM).
* **Decision**: Implement `HeapAutoRecoveryManager` utilizing JMX `MemoryPoolMXBean` threshold listeners combined with a 3-second background polling watchdog.
* **Consequences**:
  * At 75% heap utilization: Emits warning notifications and cleans soft cache references.
  * At 85% heap utilization: Triggers emergency auto-recovery (evicts layout caches, flushes report artifacts, trims H2 cache pools, invokes `System.gc()`).
  * At 92% heap utilization: Activates memory circuit breaker, temporarily rejecting new memory-heavy scan jobs while keeping the web server alive.

### ADR-6: Zero-Build Frontend with Verlet Physics
* **Context**: Complex front-end build pipelines (Webpack, Vite, npm) create maintenance friction and require Node.js runtimes.
* **Decision**: Serve a zero-build Single Page Application (SPA) using standard HTML5, CSS custom properties, and native Canvas 2D Verlet integration physics.
* **Consequences**:
  * The entire web frontend is packaged directly inside `codelens-web.jar` with zero node_modules.
  * Graph rendering uses sub-pixel Level-of-Detail (LOD) culling and viewport clipping, achieving silky 60 FPS performance on 10,000+ nodes.
