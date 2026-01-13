# bttool CLI Reference

The `bt` command-line tool provides the primary interface for running backtests, managing runs, and generating reports.

---

## Commands Overview

| Command | Description |
|---------|-------------|
| `bt run` | Execute a backtest |
| `bt list` | List all stored runs |
| `bt show` | Display run details |
| `bt diff` | Compare two runs |

---

## bt run

Execute a backtest with specified parameters.

### Syntax

```bash
bt run [OPTIONS]
```

### Options

| Option | Type | Description |
|--------|------|-------------|
| `--source` | string | Data source: `ccxt`, `yfinance`, `csv` |
| `--exchange` | string | Exchange name (for CCXT) |
| `--symbol` | string | Trading symbol (e.g., `BTC/USDT`) |
| `--file` | path | Path to CSV file (for CSV source) |
| `--interval` | string | Bar interval: `1m`, `5m`, `15m`, `1h`, `4h`, `1d` |
| `--start` | date | Start date (YYYY-MM-DD) |
| `--end` | date | End date (YYYY-MM-DD) |
| `--strategy` | path | Path to strategy file |
| `--config` | path | Path to config JSON |

### Examples

```bash
# Crypto backtest
bt run --source ccxt --exchange binance --symbol BTC/USDT \
    --interval 1h --start 2023-01-01 --end 2023-12-31

# CSV backtest
bt run --source csv --file data/my_data.csv --strategy strategies/sma_cross.py

# With config file
bt run --config configs/my_backtest.json
```

### Output

Creates a new run in `runs/<run_id>/` containing all artifacts.

---

## bt list

List all stored backtest runs.

### Syntax

```bash
bt list [OPTIONS]
```

### Options

| Option | Type | Description |
|--------|------|-------------|
| `--limit` | int | Number of runs to show (default: 20) |
| `--sort` | string | Sort by: `date`, `sharpe`, `returns` |
| `--filter` | string | Filter by symbol or strategy |

### Example Output

```
RUN_ID                              DATE        SYMBOL      SHARPE   RETURNS
────────────────────────────────────────────────────────────────────────────
a1b2c3d4e5f6...                    2024-01-15  BTC/USDT    1.45     23.5%
f6e5d4c3b2a1...                    2024-01-14  ETH/USDT    0.89     12.1%
```

---

## bt show

Display detailed information about a specific run.

### Syntax

```bash
bt show <run_id>
```

### Example Output

```
Run ID: a1b2c3d4e5f6...
Date: 2024-01-15 14:32:00
Status: Complete

Configuration:
  Source: ccxt
  Exchange: binance
  Symbol: BTC/USDT
  Interval: 1h
  Period: 2023-01-01 to 2023-12-31

Metrics:
  Total Return: 23.5%
  Sharpe Ratio: 1.45
  Max Drawdown: -12.3%
  Win Rate: 58.2%
  Total Trades: 142

Artifacts:
  runs/a1b2c3d4e5f6.../returns.parquet
  runs/a1b2c3d4e5f6.../equity.parquet
  runs/a1b2c3d4e5f6.../trades.csv
  runs/a1b2c3d4e5f6.../report.html
```

---

## bt diff

Compare two backtest runs side-by-side.

### Syntax

```bash
bt diff <run_id_1> <run_id_2>
```

### Example Output

```
                          RUN 1           RUN 2           DIFF
────────────────────────────────────────────────────────────────
Symbol                    BTC/USDT        BTC/USDT        -
Interval                  1h              4h              changed
Period                    2023-01-01      2023-01-01      -
                          2023-12-31      2023-12-31      -

Total Return              23.5%           18.2%           -5.3%
Sharpe Ratio              1.45            1.12            -0.33
Max Drawdown              -12.3%          -15.1%          -2.8%
Win Rate                  58.2%           52.1%           -6.1%
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |
| 3 | Data source error |
| 4 | Validation error |
