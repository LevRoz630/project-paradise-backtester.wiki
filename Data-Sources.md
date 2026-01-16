# Data Sources

## Supported Sources

| Source | Type | Status | Description |
|--------|------|--------|-------------|
| **CCXT** | Crypto exchanges | In development | Access to 100+ cryptocurrency exchanges |
| **Yahoo Finance** | Equities, ETFs | Planned | Free historical stock data |
| **Custom CSV** | User data | Supported | Load your own datasets |
| **IBKR** | Crypto exchanges, equities, ETFs | Planned | International multi-asset brokerage |
| **Alpaca** | Equities (stocks, ETFs), crypto, options | Planned | US-focused brokerage and market data provider |
| **Massive.com (formerly Polygon.io)** | Stocks, options, FX, crypto | Planned | US-centric market data provider |
| **Alpha Vantage** | Stocks, FX, crypto | Planned | International market data provider with primary US focus |

---

## Canonical Data Format

All sources return data in the canonical OHLCV format:

| Column | Type | Description |
|--------|------|-------------|
| `timestamp` | datetime | Bar timestamp (index) |
| `Open` | float | Opening price |
| `High` | float | Highest price |
| `Low` | float | Lowest price |
| `Close` | float | Closing price |
| `Volume` | float | Trading volume |

---

## CCXT (Cryptocurrency)

### Supported Exchanges

CCXT provides unified access to cryptocurrency exchanges including:

- Binance
- Coinbase
- Kraken
- FTX
- And 100+ others

### Usage

```python
from vectorbt.data import CCXTData

# Fetch BTC/USDT from Binance
data = CCXTData.download(
    exchange='binance',
    symbol='BTC/USDT',
    timeframe='1h',
    start='2023-01-01',
    end='2023-12-31'
)
```

### CLI

```bash
bt run --source ccxt --exchange binance --symbol BTC/USDT --interval 1h
```

---

## Yahoo Finance (Planned)

### Usage (Planned)

```python
from vectorbt.data import YFinanceData

# Fetch SPY ETF
data = YFinanceData.download(
    symbol='SPY',
    start='2023-01-01',
    end='2023-12-31'
)
```

---

## Custom CSV

### File Format

Your CSV must include these columns:

```csv
timestamp,Open,High,Low,Close,Volume
2023-01-01 00:00:00,100.0,105.0,99.0,103.0,1000000
2023-01-02 00:00:00,103.0,108.0,102.0,107.0,1200000
```

### Usage

```python
from vectorbt.data import CSVData

data = CSVData.load('path/to/your/data.csv')
```

### CLI

```bash
bt run --source csv --file path/to/your/data.csv
```

---

## IBKR (Planned)

### Usage (Planned)

```python
from ib_insync import *
# util.startLoop()  # uncomment this line when in a notebook

ib = IB()
ib.connect('127.0.0.1', 7497, clientId=1)

contract = Forex('EURUSD')
bars = ib.reqHistoricalData(
    contract, endDateTime='', durationStr='30 D',
    barSizeSetting='1 hour', whatToShow='MIDPOINT', useRTH=True)

# convert to pandas dataframe (pandas needs to be installed):
df = util.df(bars)
```

---

## Alpaca (Planned)

### Usage (Planned)

```python
from vectorbt.data import AlpacaData

# Fetch SPY ETF
data = AlpacaData.download(
    symbol='SPY',
    start='2023-01-01',
    end='2023-12-31'
)
```
Note: API key needed

---

## Massive.com (Planned)

### Usage (Planned)

```python
from vectorbt.data import PolygonData

# Fetch SPY ETF
data = PolygonData.download(
    symbol='SPY',
    start='2023-01-01',
    end='2023-12-31'
)
```
Note: API key needed

---

## Alpha Vantage (Planned)

### Usage (Planned)

```python
from vectorbt.data import AVData

# Fetch SPY ETF
data = AVData.download(
    symbol='SPY',
    start='2023-01-01',
    end='2023-12-31'
)
```

---

## Data Integrity

All data sources undergo validation:

| Check | Description |
|-------|-------------|
| **Schema** | Correct columns and types |
| **Timezone** | Consistent UTC timestamps |
| **Gaps** | Detection and handling of missing bars |
| **OHLC Logic** | High ≥ Open, Close, Low; Low ≤ Open, Close, High |

---

## Adding New Sources

To add a new data source to the vectorbt fork:

1. Create module in `vectorbt/data/`
2. Implement the standard data interface
3. Return canonical OHLCV format
4. Add tests for integrity + timezone + gap handling

See [Architecture Overview](Architecture-Overview) for repository structure.
