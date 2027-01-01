# 🔧 Update Wise

> **Know what you need. Upgrade what matters.**

[🇪🇸 Español](README.es.md)

<p align="center">
  <img src="assets/terminal.png" alt="Hardware Update Advisor on Linux" width="49%" />
  <img src="assets/terminalw.png" alt="Hardware Update Advisor on Windows" width="49%" />
</p>
<p align="center">
  <img src="assets/rise.png" alt="Rise la mascota de Update Wise" width="100%" />
</p>

<div align="center">

![Status](https://img.shields.io/badge/status-in--development-yellow)
![Version](https://img.shields.io/badge/version-0.1.0--dev-blue)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-lightgrey)
![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)

⭐ **If you find this project interesting, consider giving it a star!** ⭐

</div>

---

## ✨ What is it?

Update Wise is a cross-platform desktop application designed to analyze a computer's hardware, understand how the user actually uses it, and recommend meaningful upgrades — **without unnecessary purchases or misleading recommendations**.

The project focuses on **performance analysis first**, with compatibility, pricing, local availability, and other features planned for future releases.

---

## 🧠 How does it work?

The planned system is divided into several stages:

```text
┌──────────────────────┐
│   Hardware Detection │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   User Workloads     │
│  & Performance Goals │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Performance Model  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Bottleneck Analysis  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Upgrade Requirements │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Product Recommendation│
└──────────────────────┘
```

The important distinction is that the application will **identify the required characteristics before selecting a product**.

---

## 📊 Performance scoring

The project will use its own **multidimensional performance index**.

Rather than having a single score, performance will be evaluated according to different workloads:

```text
GPU
├── Gaming
├── Rendering
├── Compute
└── Other workloads
```

The internal scale is planned to use **0–10,000 points**, providing enough resolution for meaningful comparisons.

The score will be derived primarily from **real-world benchmark data** obtained from external sources.a

Additional hardware capabilities may also affect the suitability of a component for a particular workload.

---

## 🎯 Recommendations are workload-dependent

A component isn't simply "good" or "bad".

Its usefulness depends on what the user wants to do.

For example:

```text
             Gaming   Rendering   Compilation
CPU A          82         74           94
CPU B          91         88           76
```

The system therefore focuses on **fitness for purpose**, rather than absolute hardware rankings.

---

## 🔍 Bottleneck detection

The application will not simply identify the component with the lowest score.

Instead, it aims to determine whether a component is actually limiting the selected workload.

```text
Hardware
   +
Workload
   +
Performance requirements
        │
        ▼
┌───────────────────┐
│ Bottleneck Engine │
└─────────┬─────────┘
          │
          ▼
Actual limiting component
```

The system must also be capable of determining:

> **"You don't need to upgrade anything."**

---

## 🧮 What-if analysis

A planned feature is the ability to evaluate hypothetical upgrades.

```text
Current system
     │
     ├── Replace GPU
     │       ↓
     │    +25% estimated performance
     │
     ├── Replace CPU
     │       ↓
     │    +8%
     │
     └── Replace CPU + GPU
             ↓
          +27%
```

This allows the system to determine whether spending money on multiple components is actually worthwhile.

---

## 🛒 Product recommendations

The project separates:

### 1. Technical recommendation

```text
GPU
Performance ≥ 8,200
VRAM ≥ 12 GB
```

from:

### 2. Product selection

```text
Suitable products
       ↓
Price
Availability
Budget
Performance
Other criteria
       ↓
Ranked recommendations
```

The application should determine **what the user needs before deciding what product to recommend**.

---

## 🌎 Local availability

Future versions may support product availability based on the user's region.

The initial target includes:

- Mercado Libre
- Nearby local stores
- Other relevant retailers

Location will be **optional**, and the application will not permanently store the user's location.

---

## 🔐 Privacy

Privacy is an important design principle of the project.

The application is intended to:

- Require no account.
- Avoid permanently storing the user's location.
- Avoid collecting unnecessary personal information.
- Keep analysis local whenever possible.
- Clearly indicate when external services are involved.
- Avoid sending hardware information externally unless required and permitted.

API credentials and other sensitive project secrets will never be included in the public source code.

---

## 🌐 Data architecture

The project is being designed to support multiple external data sources.

Instead of coupling the application directly to a single API:

```text
External API
     ↓
Provider / Adapter
     ↓
Internal Data Model
     ↓
Analysis Engine
```

Different providers can therefore be replaced or added without changing the core recommendation system.

---

## 🧭 Architecture: current, proposed, future

> Labels: `[Current]` implemented · `[Proposed]` accepted proposal, not implemented · `[Future]` idea, not designed.

**[Current] — what the code does today:**

```text
C++ detection (providers + enrichers, HardwareCollector)
        ↓  --json (contract hardware.schema.json v1)
Python ingest validates (jsonschema) → SQLite catalog
        ↓
Python scoring → 0–100 per component / machine
```

- Detection (C++) answers *"What hardware exists?"*; enrichers only fill empty static specs (`fillIfEmpty`).
- Windows detection uses specialized APIs (CPUID, DXGI, SMBIOS via `GetSystemFirmwareTable`, Storage/`DeviceIoControl`, registry) with no WMI. Pure SMBIOS/text logic is unit-tested; Windows integration tests compile but still need real Windows/CI execution.
- Monitoring (C++, Linux) answers *"What is the current state?"*: `IHardwareMonitor` → `MonitorInfo` (CPU topology/usage/temperature, RAM from `/proc`). Modeling (`LinearModel` via `MetricModelManager`, configured per metric) is a separate layer from detection.
- C++ ↔ Python communicate **only** through validated JSON — no cross imports, no FFI.
- Scores are 0–100 today (the 0–10,000 scale below is the product vision; conversion is ×100). All scoring ranges are `provisional` until Phase 2 benchmarks exist.

**[Proposed] — accepted, not implemented:**

- Split **Discovery** (`IHardwareProvider` → `HardwareSnapshot`, stable info) from **Monitoring** (`IHardwareMonitor` → `TelemetrySnapshot`, dynamic telemetry). The current interface stays small; no giant provider.
- Enrichment never becomes monitoring; benchmarking never mixes with monitoring.
- Harden Windows detection: real-hardware/CI validation, CPU cache/architecture fields, and SetupAPI/CfgMgr32 only if PnP identity is needed. WMI/CIM stays a complement.

**[Future] — ideas, no design, no date:**

- An `Agent` (Discovery + Monitoring + Benchmarking + System Control) and a `Controller` (`DISCOVER` / `MONITOR` / `BENCHMARK`). Benchmarking and System Control stay ideas until a real need exists.

Full detail: [`documentation/architecture.md`](documentation/architecture.md) · proposals & 12 principles: [`documentation/props.md`](documentation/props.md) · Windows sources: [`documentation/windows.md`](documentation/windows.md).

---

## 📚 Documentation

| Document | Content |
|---|---|
| [`documentation/DOCS.md`](documentation/DOCS.md) | Full technical reference (mother document) |
| [`documentation/architecture.md`](documentation/architecture.md) | Current / Proposed / Future map + phases |
| [`documentation/props.md`](documentation/props.md) | Architectural proposals & principles |
| [`documentation/core-detection.md`](documentation/core-detection.md) | Detection deep dive (C++) |
| [`documentation/core-database.md`](documentation/core-database.md) | SQLite catalog deep dive (Python) |
| [`documentation/core-scoring.md`](documentation/core-scoring.md) | Scoring math deep dive (Python) |
| [`documentation/core-contracts.md`](documentation/core-contracts.md) | JSON contract (`hardware.schema.json`) |
| [`documentation/windows.md`](documentation/windows.md) | Windows provider + proposed sources |
| [`documentation/CHANGELOG.md`](documentation/CHANGELOG.md) | History of changes |

---

## 🖥️ Platforms

| Platform   | Priority |
| ---------- | -------- |
| 🐧 Linux   | High     |
| 🪟 Windows | High     |
| 🍎 macOS   | Future   |

**Linux monitoring requirements** (`src/core/monitor`, implemented): `/proc/stat` (CPU usage needs two samples), `/proc/meminfo` (`MemTotal`/`MemFree`/`MemAvailable`), `/sys/devices/system/cpu/cpuN/topology/` (physical cores), `/sys/class/hwmon` (`coretemp` preferred) with `thermal_zone` `x86_pkg_temp` as package fallback, plus `/proc/<pid>/status` (`Pid`/`Name`/`VmRSS`) for the process monitor. Missing sources degrade to "unknown" — monitoring never throws and needs no root (unlike SMBIOS detection).

---

## 🛠️ Technology

### Current candidates

- **C++** — Core application (detection + monitoring, implemented)
- **FTXUI** — Provisional live-monitor TUI (`update-wise-tui`, Linux only): fullscreen with **CPU / RAM / PROC / Specs** tabs: per-core temperature and per-logical-CPU usage charts, a ranked process table (RSS real vs per-PID model prediction, `m`/`n` sort keys) with one RSS chart per process, and detection specs with provenance tags. X/Y axes, 500 ms real samples + 100 ms model output
- **Qt / another cross-platform GUI framework** — Desktop interface (still evaluating, see [`documentation/ui-ux-proposal.md`](documentation/ui-ux-proposal.md))
- **SQLite** — Local catalog + ingest/seed (implemented in `src/core/database/`)
- **External APIs** — Benchmark and product data (future)

The scoring engine (Python, NumPy/SciPy) is implemented with `provisional` ranges; remaining technology choices are still being evaluated as part of the design phase.

---

## 🗺️ Roadmap

### 🚧 Phase 0 — Planning

- [x] Define project concept
- [x] Define initial scope
- [x] Define performance-first approach
- [x] Define multidimensional scoring
- [x] Define privacy principles
- [ ] Finalize architecture
- [ ] Select GUI framework
- [ ] Investigate benchmark APIs
- [ ] Design internal data model

### 🔨 V1.0 — Performance Advisor

- [x] Hardware detection on linux
- [ ] Hardware detection cross-platforms
- [ ] CPU analysis
- [ ] GPU analysis
- [ ] RAM analysis
- [ ] Storage analysis
- [ ] Dynamic user questions
- [ ] Workload model
- [ ] Performance scoring
- [ ] Bottleneck detection
- [ ] Upgrade recommendations
- [ ] "No upgrade needed" recommendations

### 🔨 V1.x — Compatibility

- [ ] Motherboard compatibility
- [ ] CPU socket compatibility
- [ ] RAM compatibility
- [ ] PSU requirements
- [ ] PCIe compatibility
- [ ] Physical constraints

### 🌎 Future

- [ ] Local store availability
- [ ] Mercado Libre integration
- [ ] Product price tracking
- [ ] Affiliate links
- [ ] Peripheral recommendations
- [ ] Additional operating systems
- [ ] Offline-first operation
- [ ] Additional workloads

---

## 💡 Design principles

### 1. Need before product

Determine what the user needs before recommending a product.

### 2. No unnecessary upgrades

If the current hardware is sufficient, the application should say so.

### 3. Explainable recommendations

Users should understand **why** something was recommended.

### 4. No artificial brand preference

Recommendations should not favor manufacturers because of commercial agreements.

### 5. Performance is contextual

A component's usefulness depends on the workload.

### 6. Privacy by design

Collect and retain as little personal information as possible.

### 7. Build for the future, don't overengineer V1

The architecture should allow future expansion without forcing unnecessary complexity into the first release.

---

## 🤝 Contributing

The project is currently in the planning and design phase.

Contribution guidelines will be established once the initial architecture and repository structure are finalized.

Ideas, discussions, benchmark research, architectural suggestions, and technical contributions will eventually be welcome.

---

## 🚀 Running

Clone the repository, configure the project with CMake, build it, and run the application:

```bash
git clone <repository-url>
cd Hardware-Update-Advisor

cmake -S . -B build
cmake --build build

sudo ./build/hardware-update-advisor
```

Live monitoring (Linux):

```bash
# Sample this machine 6 x 500 ms: REAL (Detected) vs predicted (Calculated)
cmake --build build --target devtools-monitor

# Live processes (ranked by RSS, per-PID model predictions)
cmake --build build --target devtools-processes

# Provisional monitoring TUI: fullscreen, CPU / RAM / Specs tabs
# (q quits · ←/→ or 1-4 switch tab · ↑/↓ or wheel scrolls · m/n sort processes · r re-detects)
cmake --build build --target update-wise-tui
./build/update-wise-tui
```

---

## ⭐ Support the project

If you like the idea, consider giving the repository a ⭐.

It helps the project gain visibility and makes it easier for other developers interested in hardware analysis and recommendation systems to discover it.

---

## 📜 License

**License: Another**

