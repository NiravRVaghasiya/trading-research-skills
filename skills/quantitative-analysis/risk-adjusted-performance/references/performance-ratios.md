# Drawdown and performance ratios

| Field | Value |
|---|---|
| Scope | Drawdown, Sharpe, Sortino, Calmar, tracking error, information ratio; Sharpe ratio uncertainty |
| Used by | `risk-adjusted-performance` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Notation: R(t) period simple returns; R_f(t) risk-free return for the same
period; R_b(t) benchmark return; P periods per year; n observations.

## Drawdown

```text
W(t)  = Π (1 + R(s)) for s ≤ t          wealth index, W(0) = 1
Peak(t) = max W(s) for s ≤ t
DD(t) = W(t) / Peak(t) − 1               (≤ 0)
Maximum drawdown MDD = min DD(t)
```

Spreadsheet (W in D, from row 2): peak in E `=MAX($D$2:D2)`; drawdown in F
`=D2/E2-1`; MDD `=MIN(F:F)`.

## Sharpe ratio

```text
Excess e(t) = R(t) − R_f(t)
Sharpe (per period) = mean(e) / stdev(e)
Annualized Sharpe   = Sharpe (per period) × √P
```

A per-period risk-free rate from an annual rate y: (1 + y)^(1/P) − 1.

**Uncertainty.** For independent, identically distributed returns, the
standard error of the per-period Sharpe ratio S is approximately
sqrt((1 + S²/2) / n) (Lo, 2002). Multiply by √P for the annualized ratio.
With autocorrelated returns the √P scaling itself is wrong; Lo (2002) gives
an adjustment.

## Sortino ratio

```text
Downside deviation DD_MAR = sqrt( Σ min(0, R(t) − MAR)² / n )      n = all observations
Sortino (per period)       = (mean(R) − MAR) / DD_MAR
Annualized Sortino         = (mean(R) − MAR) × P / (DD_MAR × √P)  = per-period × √P
```

MAR per period, commonly 0 or the risk-free rate; state it.

## Calmar ratio

```text
Calmar = CAGR / |MDD|          over the same window (often the last 36 months)
```

## Tracking error and information ratio

```text
Active return a(t) = R(t) − R_b(t)
Tracking error TE  = stdev(a) × √P
Information ratio  = mean(a) × P / TE
```

## Source

Lo, A. W. (2002). "The Statistics of Sharpe Ratios." *Financial Analysts
Journal*, 58(4), 36–52.
