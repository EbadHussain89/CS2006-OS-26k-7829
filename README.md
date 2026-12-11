# CS2006-OS-26k-7829
# Banker’s Algorithm for Deadlock Avoidance Simulator

An interactive, zero-dependency single-page web simulator for **Dijkstra’s Banker’s Algorithm** (Operating Systems — Project #16). It models dynamic multi-resource allocation, enforces matrix invariants in real time, executes the Safety and 4-step Resource-Request algorithms, and visualizes unsafe-state rollbacks and $O(m \cdot n^2)$ performance telemetry.

---

## Features

### Mandatory Requirements
- **Configurable Resource & Process Matrix Engine:** Supports 2–6 resource types (`A`–`F`) and up to 12 processes (`P0`–`P11`) with live-editable **Total Instances**, **Allocation**, and **Maximum** matrices, plus auto-computed **Available** and **Need** ($\text{Need} = \text{Max} - \text{Allocation}$) values.
- **Real-Time Invariant Validation:** Highlights violating cells in red and blocks execution if $\text{Allocation}[i][j] > \text{Max}[i][j]$, $\sum \text{Allocation}[i][j] > \text{Total}[j]$, or any value is negative.
- **Safety Algorithm Implementation:** Runs the exact `Work` / `Finish` check in $O(m \cdot n^2)$ time, displaying a **SAFE / UNSAFE** verdict banner, safe execution sequence, and step-by-step trace table.
- **4-Step Request Handling Pipeline:** Evaluates incoming requests sequentially:
  1. $\text{Request}_i \le \text{Need}_i$ (otherwise rejected as an error)
  2. $\text{Request}_i \le \text{Available}$ (otherwise process waits)
  3. **Tentative Allocation** ($\text{Available} - \text{Req}$, $\text{Allocation}_i + \text{Req}$, $\text{Need}_i - \text{Req}$)
  4. **Safety Check** (commits if `SAFE`, rolls back if `UNSAFE`)
- **Deadlock Avoidance Verification:** Verified against textbook and tight-contention edge cases to guarantee the system never enters an unsafe state.

### Additional Enhancements
1. **Graphical Process-Flow Visualization & Animation:** Connected process-flow diagram with an **Animate Step-by-Step** playback mode showing each process completing and releasing resources into `Work`.
2. **2-Phase Rollback Simulation & Snapshot History:** Unsafe requests animate through a 2-phase rollback—highlighting the failed tentative state in **amber** before restoring the previous safe snapshot in **rose**. Includes a manual **Undo** stack.
3. **Interactive Live Input & Presets:** Inline matrix editing, `+ / -` Process and Resource controls, and three one-click presets:
   - **Classic Silberschatz (5P, 3R):** `Total = [10, 5, 7]`, safe sequence `P1 → P3 → P4 → P0 → P2`.
   - **Unsafe Trigger Demo (5P, 3R):** Demonstrates `P0` requesting `[0, 2, 0]` passing availability checks but triggering rollback.
   - **4-Resource Scale (6P, 4R):** Demonstrates multi-resource scaling (`Total = [12, 10, 10, 8]`).
4. **Randomized Auto-Sim:** Automated request generator that stress-tests safe grants, waiting states, and unsafe rollbacks continuously.
5. **Filterable Audit Log & CSV Export:** Records every safe, unsafe, waiting, and rejected request with category filters and one-click CSV export.
6. **Live Performance Telemetry:** Measures safety-check latency via `performance.now()` and plots the last 15 runs on an inline SVG chart alongside the theoretical $O(m \cdot n^2)$ bound.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla ES6+ JavaScript
- **Graphics:** Inline SVG (Process-Flow Diagram & Latency Chart)
- **Dependencies:** None (runs completely offline in any modern browser)

---

## Project Structure

```text
.
├── bankers_algorithm_simulator.html   # Complete self-contained simulator application
├── Bankers_Algorithm_Final_Report.docx # Project documentation & comparative graphs
└── README.md                          # Project overview and usage guide
