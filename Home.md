# CodeLens Documentation Wiki

Welcome to the official **CodeLens** technical documentation and architecture wiki.

CodeLens is a high-performance, **100% offline**, zero-telemetry Java codebase intelligence and architectural exploration platform. It parses Java source repositories into Abstract Syntax Trees (AST), extracts relational topologies into an embedded database, constructs in-memory directed call graphs, computes multi-hop field mutation impact chains, performs automated code reviews, correlates Git commit churn, and precomputes 13 comprehensive architectural reports.

```
       ┌────────────────────────────────────────────────────────┐
       │             CodeLens Interactive SPA Shell             │
       │    Graph 2D · Macro 3D City · Treemap · DSM · Editor   │
       └───────────────────────────▲────────────────────────────┘
                                   │ HTTP/REST & WebSockets
       ┌───────────────────────────┴────────────────────────────┐
       │             CodeLens Javalin & Jetty Server            │
       │  API Tracker · Scope Manager · Report Engine · JVM Mgr │
       └─────────────▲─────────────────────────────▲────────────┘
                     │                             │
    ┌────────────────┴──────────────┐  ┌───────────┴─────────────┐
    │     Analysis Subsystems       │  │    Storage Subsystems   │
    │  JGraphT In-Memory Topology   │  │  H2 Embedded (LZF)      │
    │  JavaParser AST Visitor       │  │  Apache Lucene Index    │
    │  13 Intelligence Reports      │  │  HikariCP Leak Watchdog │
    │  11 Background Tasks Engines  │  │  Disk Graph Cache       │
    └───────────────────────────────┘  └─────────────────────────┘
```

---

## 📚 Documentation Index

| Section | Description |
|---|---|
| **[🚀 Getting Started & Onboarding](Getting-Started-and-Onboarding)** | Prerequisites, 2-JAR modular build, running in user space, headless CLI mode, and memory tuning. |
| **[🏛️ Architecture & System Design](Architecture-and-Design)** | Maven multi-module breakdown, core ADRs, AST ingestion mechanics, and in-memory topological models. |
| **[⚡ Background Tasks & Process Manager](Background-Tasks-and-Process-Manager)** | Complete guide to all 11 background task engines, live telemetry, and individual lifecycle controls. |
| **[📊 Intelligence Reports Suite](Intelligence-Reports-Guide)** | Deep dive into all 13 architecture & risk reports, sequential precomputation pipeline, and export formats. |
| **[🌐 Visualizations & 3D Studio](Visualizations-and-Graph-Engine)** | Force-directed 2D canvas, WebGL 3D Software City, 3D Galaxy, Dependency Structure Matrix (DSM), and Treemaps. |
| **[🔌 REST API Reference](REST-API-Reference)** | Comprehensive catalog of all REST endpoints across Scan, Graph, Reports, Git, Config, and Processes. |
| **[📦 Deployment & Operations](Deployment-and-Operations)** | Shipping methods, Docker containers, systemd service, macOS LaunchAgent, and H2 database maintenance. |

---

## ⚡ Highlights & Core Capabilities

* **100% Offline & Zero-Admin Execution**: Requires zero internet connection, zero cloud telemetry, and zero administrator privileges. Binds unprivileged port `7878` and operates completely in user space.
* **Two-JAR Modular Architecture**: Lightweight application JAR (`~1.1 MB`) and pre-shaded dependencies JAR (`~22 MB`), enabling ~3–4 second daily rebuilds.
* **13 Deep Intelligence Reports**: Precomputes 57 standalone artifacts spanning Architecture, Change Risk, Dead Code, Circular Dependencies, Archetype Governance, SQALE Technical Debt, Executive Health, AST Quality Review, Inventory Metrics, REST API Catalog, Database Access Flow, Concurrency Audit, and Offline HTML Snapshots.
* **11 Background Task Engines**: Comprehensive process hub monitoring AST Ingestion, Delta File Watcher, Call Graph Engine, Layout Engine, Module Coupling Analyzer, Lucene Indexer, Git Churn Analyzer, DB Leak Watchdog, Stress Test Runner, Heap Sentinel, and Report Precomputer.
* **Heap Auto-Recovery & Circuit Breaker**: JMX threshold monitoring and polling watchdog that automatically detects memory pressure, evicts caches, trims pooled connections, and trips circuit breakers before OutOfMemoryErrors occur.
* **Enterprise Banking & Domain Archetypes**: Built-in template support for TCS BaNCS (`{MODULE}BT`, `{MODULE}ET`, `{MODULE}TO`, `{MODULE}TC`), Spring Boot MVC, and Domain-Driven Design (DDD).

---

## 🛠️ Quick Start

### 1. Build the Application
```bash
git clone https://github.com/manvenpratap/codelens.git
cd codelens
./mvnw clean package -DskipTests
```

### 2. Run Server
```bash
java -jar codelens-app/target/codelens-app.jar
```
Open **`http://localhost:7878`** in your browser.

### 3. Headless CLI Scan
```bash
java -jar codelens-app/target/codelens-app.jar scan /path/to/java/src
```
