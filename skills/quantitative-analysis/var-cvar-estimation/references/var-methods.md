# VaR and CVaR methods

| Field | Value |
|---|---|
| Scope | Historical and parametric VaR and CVaR, horizon scaling, exceedance counting |
| Used by | `var-cvar-estimation` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Convention: L = −R is the loss; VaR and CVaR are reported as positive
numbers (a loss of 2.1% is "VaR = 2.1%").

## Historical simulation

```text
VaR(c) = the c-quantile of losses L   (equivalently −(1 − c)-quantile of returns)
CVaR(c) = mean of losses L ≥ VaR(c)
```

Spreadsheet (returns in C2:C251): VaR 95% `=-PERCENTILE.INC(C2:C251,0.05)`;
CVaR: average of returns at or below that quantile, negated:
`=-AVERAGEIF(C2:C251,"<="&PERCENTILE.INC(C2:C251,0.05))`.

Quantile conventions differ (inclusive vs exclusive, interpolation); with
small samples they give noticeably different answers. State the one used.

## Parametric (normal)

```text
VaR(c)  = z(c) × σ − μ
CVaR(c) = σ × φ(z(c)) / (1 − c) − μ
```

z(95%) = 1.645, z(99%) = 2.326; φ is the standard normal density
(φ(1.645) = 0.1031, φ(2.326) = 0.0267). μ and σ are per-period mean and
standard deviation; for short horizons μ is often set to 0 (state it).

**Worked check (synthetic):** μ = 0, σ = 1.0% daily, c = 95%: VaR = 1.645%;
CVaR = 1.0% × 0.1031 / 0.05 = 2.06%.

## Horizon scaling

```text
VaR(h periods) ≈ VaR(1 period) × √h       (μ ≈ 0, independent returns)
```

An approximation. Prefer computing returns at the target horizon when data
allows; overlapping multi-period returns are dependent and should not be
counted as independent observations.

## Exceedance backtest

For each period t, compare the realized loss with the VaR estimated using
data up to t − 1. Count exceedances x over n periods; expected count is
(1 − c) × n. Under correct coverage, x is roughly binomial(n, 1 − c): for
n = 250, c = 95%, the expected count is 12.5 with standard deviation
sqrt(250 × 0.05 × 0.95) ≈ 3.4.
