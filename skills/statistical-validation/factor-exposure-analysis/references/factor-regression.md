# Factor regression

| Field | Value |
|---|---|
| Scope | Multi-factor time-series regression: set-up, robust errors, lags, return and variance split, diagnostics |
| Used by | `factor-exposure-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Definitions

- **Factor:** a return series that stands for a common source of return, such as
  the market, or cheap minus expensive stocks.
- **Loading (β):** how much the strategy moved, on average, per unit of the
  factor.
- **Alpha (α):** average return per period left after the factors' part.

## Model

```text
R(t) − Rf(t) = α + β1 F1(t) + ... + βk Fk(t) + ε(t)

Return split:    mean(R − Rf) = α + Σ βj × mean(Fj)            (exact for least squares)
Variance split:  share of factor j = βj × cov(Fj, R) / var(R)  (shares add up to R²)
Annualized α ≈ α × periods per year
```

| Factor type | Subtract the risk-free return? |
|---|---|
| Long-only index | Yes |
| Long-short portfolio (size, value, momentum) | No: it already finances itself |
| Futures return without collateral interest | No |

## Standard errors

Ordinary errors assume independent residuals of equal size. Financial residuals
often have changing volatility and some autocorrelation. The Newey-West
estimator allows for both, up to a chosen number of lags.

| Situation | Lags (starting value) |
|---|---|
| Monthly data, no overlap | 3 |
| Daily data | 5 to 10 |
| Overlapping h-period returns | At least h − 1 |

Report which type was used. If robust errors cannot be computed, give ordinary
ones and say so.

## Lagged factors

When the strategy's prices are stale or close earlier than the factor's, add the
previous period's factor return. The loading is then the **sum** of the two
coefficients (Dimson, 1979). If the sum is clearly larger than the first alone,
the simple loading was too low.

## Diagnostics

| Check | Rule (default) | If it fails |
|---|---|---|
| Observations per factor | 10 or more | Fewer factors |
| Correlation between factors | Under 0.7 in absolute value | Keep one; separate loadings are unstable |
| Single influential months | Remove the three largest residuals and refit | Report both |
| Halves of the sample | Same sign, similar size | Report that loadings change |
| Residuals related to the previous one | Within ±2/√n | Robust errors; look for stale prices |

## Worked calculation

*Synthetic,* from the repository's worked example, n = 60 months, one factor:

```text
mean(R) = 0.580%    mean(M) = 0.885%    β = 0.514
α = 0.580 − 0.514 × 0.885 = 0.126% a month → about 1.51% a year
Market part: 0.514 × 0.885 = 0.454% a month → 5.45% a year
Standard error of α: 0.271% ordinary, 0.244% Newey-West with 3 lags
t = 0.46 or 0.51: the same reading
```

The risk-free return is taken as zero here.

## Common mistakes

- Reading `LINEST` from left to right: it returns the **last** factor first and
  the constant at the end.
- Percent on one side and decimals on the other.
- Strategy in one currency, factors in another.
- Monthly strategy returns dated at month end matched to factors dated at the
  start of the month.
- Adding factors until alpha disappears, or removing them until it appears.

## Sources

- Fama, E. F. and French, K. R. (1993). "Common Risk Factors in the Returns on
  Stocks and Bonds." *Journal of Financial Economics*, 33(1), 3-56.
- Carhart, M. M. (1997). "On Persistence in Mutual Fund Performance." *Journal
  of Finance*, 52(1), 57-82.
- Newey, W. K. and West, K. D. (1987). "A Simple, Positive Semi-Definite,
  Heteroskedasticity and Autocorrelation Consistent Covariance Matrix."
  *Econometrica*, 55(3), 703-708.
- Dimson, E. (1979). "Risk Measurement When Shares Are Subject to Infrequent
  Trading." *Journal of Financial Economics*, 7(2), 197-226.
- Harvey, C. R., Liu, Y. and Zhu, H. (2016). "... and the Cross-Section of
  Expected Returns." *Review of Financial Studies*, 29(1), 5-68.

Bibliographic details were checked; the papers' results were not reproduced.
