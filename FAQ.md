# Frequently Asked Questions

## General

### Are we writing the backend on our own?

**No.** We are using existing optimized and tested backends. The execution engine is a forked version of vectorbt v1, which handles all the trading logic, portfolio simulation, and performance calculations.

Our focus is on the **platform layer** that wraps around the engine:
- Data source integration
- Reproducibility and provenance
- Standardized reporting
- Run registry

---

### Why don't you just use advanced platforms that already have reporting and all necessary tools included?

We are aiming for **interpretability** to create an easy-to-learn toolkit rather than a one-fits-all solution that would take tens of hours to learn and even more to meaningfully contribute to.

| Advanced Platforms | Our Approach |
|-------------------|--------------|
| Steep learning curve | Gentle learning curve |
| Many features, complex | Focused, simple |
| Hard to contribute | Easy to extend |
| Black-box execution | Transparent assumptions |

---

### Why don't you aim/adopt to use TOB (top of the book) or L2/L3 data?

That data is **hard to access** for students and usually requires:
- Perpetual hoarding via WebSockets
- Expensive data vendor subscriptions
- Significant storage infrastructure

This makes it hard for an average student society unless they are serious about it—at which point they might as well use more advanced tools designed for that purpose.

Our focus on **OHLCV data** means:
- Free data sources available (CCXT, Yahoo Finance)
- Reasonable storage requirements
- Sufficient for learning and most strategy types

---

## Technical

### Why fork vectorbt instead of using it as a dependency?

Forking allows us to:
- Add data sources directly in `vectorbt.data`
- Ensure consistent behavior across versions
- Pin exact versions for reproducibility
- Make targeted improvements without waiting for upstream

---

### What does "signal shift +1" mean?

This is a critical assumption for avoiding **lookahead bias**:

```
Bar N:     Signal computed using data up to bar N close
Bar N+1:   Signal executed at bar N+1 open price
```

This ensures:
- Signals use only past data (no lookahead)
- Execution price is realistic (can't trade at close)
- Results are achievable in live trading

---

### Why are artifacts in Parquet format?

Parquet provides:
- **Compression** - smaller file sizes
- **Fast reads** - columnar format
- **Type preservation** - no CSV parsing issues
- **Pandas integration** - native read/write

---

### Can I use my own data?

Yes! Custom CSV files are supported. Your data must have:
- `timestamp` column (or datetime index)
- `Open`, `High`, `Low`, `Close`, `Volume` columns

See [Data Sources](Data-Sources) for format details.

---

### How do I add a new data source?

1. Create a module in `vectorbt/data/`
2. Implement the standard data interface
3. Return canonical OHLCV format
4. Add tests for data integrity

See [Architecture Overview](Architecture-Overview) for structure details.

---

## Reproducibility

### How does the run registry ensure reproducibility?

Each run captures:
- **Config hash** - unique run_id from parameters
- **Data hash** - fingerprint of input data
- **Dependency versions** - exact package versions
- **Full config** - all parameters recorded

Given the same inputs and environment, results are identical.

---

### What if I get different results on a different machine?

Check:
1. **Python version** - must match
2. **Package versions** - use `versions.txt` to recreate environment
3. **Data source** - exchange data may update retroactively
4. **Random seed** - ensure seed is set for any randomness

---

## Permutation Testing

### How many permutations should I run?

| Purpose | Recommended |
|---------|-------------|
| Quick check | 100-500 |
| Publication | 1000+ |
| High confidence | 10000+ |

More permutations = more reliable p-values, but longer runtime.

---

### My strategy has p > 0.05—does that mean it's bad?

Not necessarily. It means you **cannot reject the null hypothesis** that random timing could achieve similar results. Consider:
- Increasing permutation count for more precision
- Examining out-of-sample performance
- Testing on different time periods
- Evaluating other aspects (drawdown, consistency)

---
