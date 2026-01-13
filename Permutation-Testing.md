# Permutation Testing

Permutation testing provides statistical validation of strategy performance by comparing results against a null distribution of randomized signals.

---

## Why Permutation Testing?

Traditional backtesting can lead to **pure luck** - strategies that look good on some section of historical data but really are a product of a coinidence rather than a proven hypotheis. Permutation testing helps answer:

> "Is this strategy's performance statistically significant, or could random signals achieve similar results?"

---

## How It Works

### 1. Run Original Backtest

Execute the strategy normally and record metrics:
- Sharpe ratio
- Total return
- Max drawdown
- etc.

### 2. Generate Null Distribution

Shuffle the strategy signals N times and re-run:

```
Original signals: [1, 0, -1, 1, 1, 0, -1, ...]
Shuffled run 1:   [0, 1, 1, -1, 0, 1, -1, ...]
Shuffled run 2:   [-1, 1, 0, 0, 1, -1, 1, ...]
...
Shuffled run N:   [1, -1, 0, 1, 0, -1, 1, ...]
```

### 3. Calculate P-Values

Compare original metrics to null distribution:

```
p-value = (# shuffled runs ≥ original) / N
```

---

## Shuffle Procedure

The shuffle procedure is documented and reproducible:

| Parameter | Description |
|-----------|-------------|
| **Method** | Random permutation of signal sequence |
| **Seed** | Fixed for reproducibility |
| **Preserved** | Total signal count, position sizes |
| **Shuffled** | Timing of signals |

This tests whether the **timing** of signals matters, not just the overall exposure.

---

## Output

### Artifacts

Permutation results are stored in `permutation.json`:

```json
{
  "n_permutations": 1000,
  "seed": 42,
  "results": {
    "sharpe_ratio": {
      "observed": 1.45,
      "null_mean": 0.12,
      "null_std": 0.34,
      "p_value": 0.003,
      "percentile": 99.7
    },
    "total_return": {
      "observed": 0.235,
      "null_mean": 0.02,
      "null_std": 0.08,
      "p_value": 0.008,
      "percentile": 99.2
    }
  },
  "distributions": {
    "sharpe_ratio": [0.1, -0.2, 0.3, ...],
    "total_return": [0.01, -0.03, 0.05, ...]
  }
}
```

### Report Section

The report includes:

- **Histogram** of null distribution with observed value marked
- **P-values** for each metric
- **Significance indicators** (*, **, ***)

---

## Interpreting Results

| P-Value | Interpretation |
|---------|----------------|
| p < 0.01 | Strong evidence strategy is significant (***) |
| p < 0.05 | Moderate evidence strategy is significant (**) |
| p < 0.10 | Weak evidence strategy is significant (*) |
| p ≥ 0.10 | Cannot reject null hypothesis |

### Example Interpretation

```
Sharpe Ratio: 1.45 (p = 0.003***)
  → Only 0.3% of random strategies achieved this Sharpe
  → Strong evidence of genuine predictive power

Total Return: 23.5% (p = 0.008***)
  → Only 0.8% of random strategies achieved this return
  → Strong evidence of genuine predictive power
```

---

## Multiple Testing Correction

When testing multiple metrics, apply corrections:

| Method | Description |
|--------|-------------|
| **Bonferroni** | p_adjusted = p × n_tests |
| **Holm** | Step-down procedure |
| **FDR** | False discovery rate control |

```json
{
  "permutation": {
    "correction": "bonferroni"
  }
}
```

---

## Performance

Permutation testing is computationally intensive:

| N Permutations | Approx. Time |
|----------------|--------------|
| 100 | ~1 minute |
| 1000 | ~10 minutes |
| 10000 | ~2 hours |

### Parallelization

Enable parallel execution:

```json
{
  "permutation": {
    "parallel": true,
    "n_jobs": -1  // Use all CPU cores
  }
}
```

---

## Best Practices

1. **Use at least 1000 permutations** for reliable p-values
2. **Apply multiple testing correction** when testing many metrics
3. **Report all metrics**, not just significant ones
4. **Document the shuffle procedure** for reproducibility
5. **Be skeptical** of strategies with p > 0.05

---

## References

- [YouTube: Statistical Significance Testing](https://www.youtube.com/watch?v=NLBXgSmRBgU&t=808s)
- White, H. (2000). "A Reality Check for Data Snooping"
- Romano, J.P. & Wolf, M. (2005). "Stepwise Multiple Testing"
