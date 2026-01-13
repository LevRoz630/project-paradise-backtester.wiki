# Run Registry

The run registry provides versioned storage and tracking of all backtest runs, enabling reproducibility, comparison, and full provenance tracking.

---

## Overview

Every backtest run is stored with:

- **Unique run_id** based on configuration hash
- **Full artifacts** (returns, equity, trades, metrics)
- **Configuration snapshot** for reproducibility
- **Dependency versions** for environment recreation

---

## Run ID Generation

```
run_id = sha256(canonical_config.json)
```

The canonical config includes:
- Data source and parameters
- Date range
- Strategy configuration
- Execution parameters

This ensures:
- **Deterministic IDs** - Same config = same run_id
- **Deduplication** - Identical runs detected automatically
- **Reproducibility** - Config fully describes the run

---

## Storage Layout

```
runs/
├── a1b2c3d4e5f6.../
│   ├── returns.parquet
│   ├── equity.parquet
│   ├── trades.csv
│   ├── metrics.json
│   ├── config.json
│   ├── versions.txt
│   ├── report.html
│   └── report.pdf
├── f6e5d4c3b2a1.../
│   └── ...
└── registry.json          # Index of all runs
```

---

## Registry Index

The `registry.json` file maintains an index of all runs:

```json
{
  "runs": [
    {
      "run_id": "a1b2c3d4e5f6...",
      "timestamp": "2024-01-15T14:32:00Z",
      "symbol": "BTC/USDT",
      "interval": "1h",
      "total_return": 0.235,
      "sharpe_ratio": 1.45,
      "path": "runs/a1b2c3d4e5f6..."
    }
  ]
}
```

---

## CLI Commands

### List Runs

```bash
bt list

RUN_ID                              DATE        SYMBOL      SHARPE   RETURNS
────────────────────────────────────────────────────────────────────────────
a1b2c3d4e5f6...                    2024-01-15  BTC/USDT    1.45     23.5%
f6e5d4c3b2a1...                    2024-01-14  ETH/USDT    0.89     12.1%
```

### Show Run Details

```bash
bt show a1b2c3d4e5f6...
```

### Compare Runs

```bash
bt diff a1b2c3d4e5f6... f6e5d4c3b2a1...
```

---

## Provenance Tracking

Each run captures full provenance:

| Component | Tracked Information |
|-----------|---------------------|
| **Code** | Strategy file hash, bttool version |
| **Config** | All parameters, execution settings |
| **Data** | Source, date range, data hash |
| **Environment** | Python version, all dependency versions |

This enables:
- **Exact reproduction** of any run
- **Debugging** of unexpected results
- **Auditing** for competitions/publications

---

## Duplicate Detection

When running a backtest:

1. Config is canonicalized
2. run_id is computed
3. If run_id exists, user is notified
4. Option to skip or re-run

```bash
bt run --config my_config.json

> Run a1b2c3d4e5f6... already exists
> Use --force to re-run
```

---

## Programmatic Access

```python
from bttool.registry import Registry

reg = Registry()

# List all runs
for run in reg.list():
    print(f"{run.run_id}: {run.symbol} - Sharpe: {run.sharpe_ratio}")

# Get specific run
run = reg.get("a1b2c3d4e5f6...")

# Load run artifacts
returns = run.load_returns()
metrics = run.load_metrics()
```

---

## Best Practices

1. **Don't modify runs/** directly - use CLI commands
2. **Commit registry.json** for shared tracking
3. **Use meaningful strategy names** for filtering
4. **Archive old runs** periodically to manage disk space
