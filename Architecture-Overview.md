# Architecture Overview

## Scope (v1)

### Goal

Teaching-focused OHLCV backtesting + reporting tool that:

- Uses **forked vectorbt v1** as the execution + data backend
- Adds missing **data sources inside vectorbt** (e.g., CCXT)
- Runs on any resampled interval from a base dataset
- Exports standardized artifacts + schema validation
- Generates offline `report.html` + `report.pdf`
- Includes permutation testing
- Stores versioned runs via a registry

---

## Key Assumptions

These assumptions are fixed and must be documented + pinned:

| Assumption | Details |
|------------|---------|
| **Execution Engine** | vectorbt trading logic used as-is |
| **Bar Model** | Bar-based; no intrabar dynamics/partial fills |
| **Signal Timing** | Signals computed on close, **shifted +1**, executed at **next open** |
| **Conflict Rules** | vectorbt conflict rules and cost model fixed |
| **Parameter Recording** | All `from_signals` params recorded |
| **Version Pinning** | vectorbt + dependencies pinned; versions + data hash recorded per run |

---

## Repository Structure

```
repo/
  vectorbt/                    # forked upstream
    vectorbt/
      data/                    # add ccxt + new sources here
    tests/
    pyproject.toml

  bttool/
    bttool/
      cli.py                   # bt run, bt list, bt show, bt diff
      assumptions.md           # documented assumptions
      backtest.py              # runner logic
      artifacts.py             # output generation
      registry.py              # run versioning
      metrics.py               # metric calculations
      permutation.py           # statistical testing
      report.py                # HTML/PDF generation
      template.html            # report template
    tests/
      test_no_leakage_shift.py # signal shift validation
      test_golden_run.py       # determinism test
    pyproject.toml

  runs/                        # gitignored, stores run outputs
```
---

## Deliverables Summary

| ID | Deliverable | Description |
|----|-------------|-------------|
| D1 | Vectorbt Fork | Data sources (CCXT first) in `vectorbt.data` |
| D2 | Backtest Runner | `bttool` CLI for running backtests |
| D3 | Artifacts | Standardized output files with validation |
| D4 | Run Registry | Versioned storage with provenance |
| D5 | Reports | Offline HTML/PDF generation |
| D6 | Permutation Testing | Statistical significance testing |

See [Development Roadmap](Development-Roadmap) for implementation details.
