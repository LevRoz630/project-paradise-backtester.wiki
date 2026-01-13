# Problem Statement

## TL;DR

Student trading societies can't reliably use existing engines because high turnover, mixed skill levels, and laptop-based workflows make data handling, reproducibility, and standardized evaluation too hard to maintain. Existing tools run strategies but assume students will build the missing infrastructure: versioned datasets, run provenance, comparable evaluation rules, and publish-ready reporting, so societies end up with one-off, non-reproducible backtests. We are building the student-first platform layer that standardizes this workflow (and optionally synthetic market simulations) so students can learn, compete, and publish results consistently.

---

## The Problem

Student quantitative trading societies need a way to produce **reproducible, comparable, and publishable** research outcomes despite operating under constraints that professional trading teams do not face:

| Constraint | Impact |
|------------|--------|
| **High member turnover** | Knowledge loss each term, repeated setup work |
| **Mixed skill levels** | Inconsistent code quality and practices |
| **Limited time** | Can't maintain complex infrastructure |
| **Decentralized compute** | Personal laptops (often Windows), no shared servers |

In practice, these constraints make it difficult to maintain consistent infrastructure, data pipelines, and evaluation standards across cohorts, leading to:

- Repeated "reinvention" each term
- Results that are **one-off, irreproducible, and not comparable**
- Reliance on ad-hoc scripts and inconsistent data sources (e.g., scraped/free APIs)
- Broken reproducibility and undermined competition integrity

---

## The Gap

Existing solutions such as **LEAN (QuantConnect)** and **NautilusTrader** provide powerful backtesting and execution engines, but they assume users can build and maintain the surrounding workflow:

- Clean, versioned datasets
- Standardized validation and cost assumptions
- Run provenance tracking
- Reporting

They also presume full access to quality low-level data which students can hardly obtain. Commercial platforms may reduce some friction through managed infrastructure, but they often constrain local-first workflows and introduce costs difficult to justify for student groups.

---

## Our Solution

A **student-first platform layer** that standardizes the full workflow needed for learning, competitions, and publishable research:

| Component | Description |
|-----------|-------------|
| **Curated Datasets** | Validated historical datasets with versioning |
| **Run Registry** | Automatic tracking of code/config/data provenance |
| **Evaluation Harness** | Standardized metrics and assumptions |
| **Automated Reports** | Publish-ready HTML/PDF output |
| **Safe Deployment** | Paper-first paths for broker connections |

---

## Future: Synthetic Market Simulation

Integrating **synthetic limit-order-book market simulation** enables university-wide competitions under controlled and repeatable market scenarios:

- Stress regimes
- Low-liquidity environments
- Volatility shocks

This allows fair evaluation and deeper learning beyond fitting to historical data.
