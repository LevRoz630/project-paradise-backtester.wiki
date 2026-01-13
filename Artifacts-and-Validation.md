# Artifacts & Validation

Every backtest run produces a standardized set of output files (artifacts) that undergo schema validation to ensure consistency and reproducibility.

---

## Output Directory Structure (Example)

```
runs/<run_id>/
├── returns.parquet      # Strategy returns time series
├── equity.parquet       # Equity curve
├── trades.csv           # Individual trade log
├── metrics.json         # Performance metrics
├── config.json          # Run configuration
├── versions.txt         # Dependency versions
├── report.html          # Interactive HTML report
└── report.pdf           # PDF report
```

---

## Artifact Specifications

### returns.parquet

Time series of strategy returns.

| Column | Type | Description |
|--------|------|-------------|
| `timestamp` | datetime | Bar timestamp (index) |
| `returns` | float | Period return |
| `cumulative_returns` | float | Cumulative return |

### equity.parquet

Equity curve over time.

| Column | Type | Description |
|--------|------|-------------|
| `timestamp` | datetime | Bar timestamp (index) |
| `equity` | float | Portfolio value |
| `drawdown` | float | Current drawdown |

### trades.csv

Log of all executed trades.

| Column | Type | Description |
|--------|------|-------------|
| `entry_time` | datetime | Trade entry timestamp |
| `exit_time` | datetime | Trade exit timestamp |
| `direction` | string | `long` or `short` |
| `size` | float | Position size |
| `entry_price` | float | Entry price |
| `exit_price` | float | Exit price |
| `pnl` | float | Profit/loss |
| `return` | float | Percentage return |
| `fees` | float | Transaction fees |

### metrics.json

Summary performance metrics.

```json
{
  "total_return": 0.235,
  "annualized_return": 0.28,
  "sharpe_ratio": 1.45,
  "sortino_ratio": 1.82,
  "max_drawdown": -0.123,
  "win_rate": 0.582,
  "profit_factor": 1.67,
  "total_trades": 142,
  "avg_trade_return": 0.0165,
  "avg_win": 0.042,
  "avg_loss": -0.025
}
```

### config.json

Full run configuration for reproducibility.

```json
{
  "run_id": "a1b2c3d4e5f6...",
  "timestamp": "2024-01-15T14:32:00Z",
  "source": {
    "type": "ccxt",
    "exchange": "binance",
    "symbol": "BTC/USDT"
  },
  "data": {
    "start": "2023-01-01",
    "end": "2023-12-31",
    "interval": "1h",
    "hash": "sha256:..."
  },
  "strategy": {
    "name": "sma_crossover",
    "parameters": {}
  },
  "execution": {
    "signal_shift": 1,
    "execution_price": "open",
    "fees": 0.001
  }
}
```

### versions.txt

Pinned dependency versions.

```
vectorbt==0.25.0
pandas==2.0.0
numpy==1.24.0
ccxt==4.0.0
python==3.10.0
```

---

## Run ID Generation

Each run is assigned a unique identifier:

```
run_id = sha256(canonical_config.json)
```

This ensures:
- Same configuration always produces same run_id
- Easy deduplication of runs
- Deterministic storage paths

---

## Schema Validation

All artifacts are validated against their schemas:

| Validation | Description |
|------------|-------------|
| **Column Check** | Required columns present |
| **Type Check** | Correct data types |
| **Range Check** | Values within expected bounds |
| **Consistency** | Cross-artifact consistency |

### Validation Errors

If validation fails, the run is marked as invalid and errors are logged:

```
VALIDATION ERROR: trades.csv
  - Column 'pnl' contains NaN values
  - Column 'entry_price' has negative values
```

---

## Accessing Artifacts Programmatically

```python
import pandas as pd
import json

run_id = "a1b2c3d4e5f6..."

# Load returns
returns = pd.read_parquet(f"runs/{run_id}/returns.parquet")

# Load metrics
with open(f"runs/{run_id}/metrics.json") as f:
    metrics = json.load(f)
```
