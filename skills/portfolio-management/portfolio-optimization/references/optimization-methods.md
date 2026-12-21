# Optimisation methods and estimation error

| Field | Value |
|---|---|
| Scope | Objectives, two-asset solutions, shrinkage, resampling and stability tests |
| Used by | `portfolio-optimization` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Two-asset minimum variance (by hand)

```text
w₁ = (σ₂² − ρσ₁σ₂) ÷ (σ₁² + σ₂² − 2ρσ₁σ₂),   w₂ = 1 − w₁
```

*Synthetic:* σ₁ = 20%, σ₂ = 10%, ρ = 0.2.
Numerator = 0.01 − 0.2×0.2×0.1 = 0.006. Denominator = 0.04 + 0.01 − 0.008 =
0.042. w₁ = 14.3%, w₂ = 85.7%. σp = √(0.143²×0.04 + 0.857²×0.01 +
2×0.143×0.857×0.2×0.2×0.1) ≈ 9.6%, below the safer asset's 10%.

## Why optimisers go to extremes

Mean-variance gives most weight to assets whose estimated return is high
relative to their risk. Estimates with the largest errors in their favour
look best, so the optimiser concentrates in them. A small change in an
expected return can move a weight by tens of points.

## Remedies

| Remedy | Idea | Note |
|---|---|---|
| Constraints | Caps and floors | Simple; the binding caps then drive the answer |
| Covariance shrinkage | Blend the sample matrix with a structured target | Ledoit, O. and Wolf, M. (2004). "Honey, I Shrunk the Sample Covariance Matrix." *Journal of Portfolio Management*, 30(4), 110-119 |
| Equilibrium returns | Infer returns implied by benchmark weights, then add views | Black, F. and Litterman, R. (1992). "Global Portfolio Optimization." *Financial Analysts Journal*, 48(5), 28-43 |
| Resampling | Solve on many bootstrap samples and average the weights | Gives ranges; averaged weights are not guaranteed efficient |
| Risk-based objectives | Minimum variance, risk parity, maximum diversification | Avoid expected returns entirely |

Evidence that simple equal weighting is hard to beat out of sample:
DeMiguel, V., Garlappi, L. and Uppal, R. (2009). "Optimal Versus Naive
Diversification: How Inefficient Is the 1/N Portfolio Strategy?" *Review of
Financial Studies*, 22(5), 1915-1953.

## Stability test

1. Draw new expected returns: each μᵢ plus noise with the size of its
   standard error (for example σᵢ ÷ √years of data).
2. Re-solve; repeat 200 or more times.
3. Report, per asset, the 10th, 50th and 90th percentile weight.

*Synthetic:* an asset with 15% volatility and 10 years of data has a mean
return standard error of about 15% ÷ √10 ≈ 4.7% a year, often larger than
the return difference between assets that drives the solution.

## Common mistakes

- Calling an in-sample frontier "achievable".
- Optimising on gross returns and ignoring turnover cost.
- Using a covariance matrix estimated with fewer observations than assets.
