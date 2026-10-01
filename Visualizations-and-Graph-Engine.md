# Visualizations & Graph Studio

CodeLens provides an extensive suite of 2D and 3D visualizers designed to transform complex, multi-thousand-class Java systems into intuitive spatial representations.

---

## 🎨 Overview of Visualization Views

| View | Technology | Purpose | Key Hotkeys |
|---|---|---|---|
| **Graph Canvas** | HTML5 Canvas 2D | Force-directed call hierarchy, blast radius, and field impact chains | `1`, `Space` (freeze), `H` (heat), `F` (fit) |
| **3D Software City** | Three.js WebGL | Codebase urban layout: buildings represent classes, height denotes complexity | `M` (open 3D Studio) |
| **3D Force Galaxy** | Three.js WebGL | Cosmic celestial layout with 3D force physics and orbital camera | `M` |
| **Dependency Matrix (DSM)**| Canvas & SVG | N×N adjacency matrix with method drilldown, cycles, and feedback loops | In 3D / Macro Studio |
| **Treemap** | Canvas 2D | Nested rectangular hierarchy mapped by LOC, methods, and complexity | In 3D / Macro Studio |
| **Sunburst** | Canvas 2D | Concentric radial hierarchy visualizing package depths and class sizes | In 3D / Macro Studio |
| **Chord Diagram** | SVG / Canvas 2D | Circular cross-package dependency ribbons and coupling flows | In 3D / Macro Studio |

---

## 🕸️ 1. Interactive 2D Graph Canvas

The primary 2D graph engine is built with a custom physics engine running native **Verlet integration**, completely eliminating bloated external graph libraries.

### Key Capabilities:
* **BFS Traversal Depth**: Switch between `1`, `2`, `3`, `5`, `8`, `15` hops, or `Max` using top depth pills to dynamically expand or isolate call trees.
* **Upstream vs Downstream Navigation**:
  * Click **`⬆ Callers`** in the Inspector to traverse incoming call chains.
  * Click **`⬇ Callees`** to traverse outgoing invocations.
* **Field-to-Method Mutation Chains**: Selecting any mutable field and clicking **`🔗 Propagation Chain`** highlights the complete multi-hop pipeline:
  $$\text{Field} \longleftarrow \text{Direct Writers} \longleftarrow \text{Calling Triggers}$$
* **Package Convex Hulls**: Automatically calculates geometric convex hulls enclosing related types in a package, rendering translucent colored community boundaries.
* **Animated Call Flow Particles**: Dynamic particle streams travel along edges indicating invocation direction and runtime sequence.
* **Behavioral Hotspots Heat Shader (`H`)**: Overlays a heat gradient ranging from cool emerald (low risk) to intense blazing crimson (high CC $\times$ high churn) directly onto graph vertices.
* **Radar Minimap**: Bottom-right interactive radar map displaying full canvas coordinates with a draggable viewport rectangle.

---

## 🏙️ 2. WebGL 3D Software City

Accessible via **`M`** or the top-right **`3D Studio`** button, the 3D Software City renders codebases as procedural 3D urban landscapes:

```
          ┌──┐
          │  │ ◄ Height = Cyclomatic Complexity (CC)
       ┌──┤  │
       │  │  │
    ┌──┴──┴──┴──┐
    │  District │ ◄ City Blocks = Packages & Subsystems
    └───────────┘
```

* **Ground Districts**: Represent Java packages and Maven modules, arranged with spatial margin buffers.
* **Buildings**: Each building represents a Java class:
  * **Footprint Area ($X \times Z$)**: Proportional to Lines of Code (LOC).
  * **Building Height ($Y$)**: Proportional to Cyclomatic Complexity ($CC$).
  * **Building Color**: Mapped to Git commit churn or quality risk score (Emerald $\to$ Amber $\to$ Ruby).
* **Navigation Controls**: Left-click drag to orbit/rotate; right-click drag to pan; scroll wheel to zoom; click any building to focus and inspect members.

---

## 🌌 3. WebGL 3D Force Galaxy

The 3D Force Galaxy maps classes and dependencies as a cosmic star system:
* High-centrality classes act as gravitational galactic cores.
* Peripheral helper classes orbit outward in concentric spiral shells.
* Three.js post-processing pipeline adds real-time bloom shaders, chromatic vignette, and anti-aliasing passes.

---

## 📐 4. Dependency Structure Matrix (DSM)

The DSM displays an $N \times N$ matrix showing mutual dependencies between system components with interactive hierarchical drilldown:

1. **Top-Level Modules**: Shows cross-module coupling and dependency counts.
2. **Package Drilldown**: Double-click any module header to expand its internal package matrix.
3. **Class Drilldown**: Double-click any package to view class-to-class interactions.
4. **Method Invocation Matrix**: Double-click any class to drill down to exact method-level invocations.
5. **Cycle Detection**: Highlights circular feedback loops above the diagonal in distinct red badges.
6. **Export Options**: Export the full matrix structure as CSV or JSON.

---

## ⚡ Scalability Architecture (125,000+ Classes)

CodeLens employs several rendering optimizations to handle massive enterprise codebases:
* **Quotient Graph Rollups**: At high zoom levels, the graph collapses individual classes into package-level or module-level super-nodes, reducing active edge counts from millions to thousands.
* **Sub-Pixel Level-of-Detail (LOD) Culling**: Nodes whose projected screen radius falls below 1.5 pixels are culled from rendering passes, preventing GPU fill-rate exhaustion.
* **Spatial Viewport Clipping**: Physics and canvas drawing routines prune entities outside the active viewport bounding box.
* **Sparse Matrix Memory Representation**: The DSM avoids allocating full $N \times N$ arrays in RAM, using sparse coordinate mappings with row-pointer indices.
