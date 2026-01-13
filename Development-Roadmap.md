# Development Roadmap

## Version 1 (v1) - Current Focus

### Deliverables

| ID | Deliverable | Description |
|----|-------------|-------------|
| D1 | Vectorbt Fork: Data Sources | Add CCXT and other sources inside vectorbt |
| D2 | Backtest Runner (bttool) | CLI for running backtests |
| D3 | Artifacts + Validation | Standardized outputs with schema validation |
| D4 | Run Registry | Versioned storage with provenance |
| D5 | Offline Reports | HTML/PDF report generation |
| D6 | Permutation Testing | Statistical significance testing |

---

## Weekly Breakdown

### Week 1: Assumptions + Vectorbt Fork + Runner Skeleton

**Tasks:**
- Write `assumptions.md`, embed into `config.json` + report
- Implement CCXT source inside vectorbt fork + basic tests
- Implement bttool runner: source → resample → signals → shift → from_signals
- Artifact writer + validator
- Run_id hashing + folder layout
- Add "fail if not shifted" unit test

**Acceptance Criteria:**
Deterministic run produces artifacts and passes no-leakage guard.

---

### Week 2: Reporting + Registry

**Tasks:**
- Metrics module + `metrics.json`
- `report.html` from artifacts only
- Registry index + `bt list/show/diff`
- `report.pdf` pipeline (Playwright/Chromium)

**Acceptance Criteria:**
Offline HTML/PDF and registry working.

---

### Week 3: Permutations

**Tasks:**
- Permutation executor (parallelizable)
- Store distributions + p-values
- Add report section

**Acceptance Criteria:**
Reproducible null distributions and significance reporting.

---

### Week 4: Hardening

**Tasks:**
- Golden dataset fixture + golden metrics hash
- CI + dependency pinning
- Docs: adding a new vectorbt data source + strategy template

**Acceptance Criteria:**
CI enforces determinism, schema, and no leakage.

---

## Version 2 (v2) - Future

### Planned Features

| Feature | Description |
|---------|-------------|
| **Regime Detection** | Automatic market regime identification |
| **Synthetic Data** | ydata-synthetic market simulation |
| **More Data Sources** | Yahoo Finance, Alpha Vantage, etc. |
| **Advanced Metrics** | Factor analysis, attribution |
| **Web Dashboard** | Browser-based run management |

### Scope Changes from Original Plan

| Change | Description |
|--------|-------------|
| Regime Detection | Removed from v1, deferred to v2 |
| Synthetic Simulation | ydata-synthetic deferred to v2 |

Same data/artifact contracts will be maintained for v2 compatibility.

---

## Technical Decisions

### Why Vectorbt Fork?

- **Proven execution engine** - tested, optimized
- **Familiar to students** - popular in quant community
- **Extensible** - can add data sources directly
- **Bar-based model** - appropriate for OHLCV data

### Why Not Build Custom Engine?

- **Avoid reinventing the wheel** - execution is solved
- **Focus on differentiators** - reproducibility, reporting, registry
- **Faster time to value** - can focus on platform layer

---
