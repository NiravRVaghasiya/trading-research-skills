# Volatility estimators

| Field | Value |
|---|---|
| Scope | Sample, EWMA and range-based volatility estimators; annualization; approximate confidence intervals |
| Used by | `volatility-estimation` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Sample standard deviation

```text
σ = sqrt( Σ (r(i) − r̄)² / (n − 1) )            n returns in the window
Annualized σ = σ × √P                            P periods per year
```

Spreadsheet (returns in C3:C62): `=STDEV.S(C3:C62)*SQRT(252)`.

## EWMA (exponentially weighted)

```text
σ²(t) = λ × σ²(t−1) + (1 − λ) × r(t−1)²
```

Conventionally zero-mean. λ = 0.94 for daily data is a widely used
convention (from the RiskMetrics methodology); effective memory is roughly
1 / (1 − λ) ≈ 17 days. Seed with the sample variance of an initial window.
σ(t) here is the estimate for period t made with data up to t − 1.

## Range-based estimators (per period, then annualize)

```text
Parkinson:     σ² = (1 / (4 ln 2)) × mean( ln(H/L)² )
Garman–Klass:  σ² = mean( 0.5 × ln(H/L)² − (2 ln 2 − 1) × ln(C/O)² )
```

Both assume continuous trading with no jumps between sessions; with
overnight gaps they underestimate close-to-close volatility. Add an
overnight component, or use close-to-close, when gaps matter.

## Annualization

√P scaling assumes returns are independent and identically distributed.
With positive autocorrelation it understates longer-horizon volatility;
with negative autocorrelation it overstates it.

## Approximate confidence interval for σ

For roughly normal, independent returns, the standard error of the sample
σ is about σ / sqrt(2(n − 1)). An approximate 95% interval is
σ × (1 ± 1.96 / sqrt(2(n − 1))). Fat tails make the true interval wider.

**Worked check (synthetic):** σ = 1.2% daily, n = 61 → standard error ≈
1.2% / sqrt(120) = 0.110%; 95% interval ≈ 0.99% to 1.41% daily;
annualized with P = 252: about 15.6% to 22.5% (point estimate 19.05%).
