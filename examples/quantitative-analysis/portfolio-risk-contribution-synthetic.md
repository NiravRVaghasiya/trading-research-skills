# Risk contribution in a three-fund portfolio (synthetic inputs)

| Field | Value |
|---|---|
| Demonstrates | Skill `portfolio-risk-decomposition` 0.1.0 |
| Data | **Synthetic.** Assumed annualized volatilities and correlations for three made-up funds |
| Key assumptions | Volatilities and correlations are given, not estimated; long-only; no cash |
| How figures were produced | Python script; equal-weight portfolio volatility re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not a recommendation for any
> allocation.

## Scenario

"I hold three funds in equal amounts. Is my risk spread equally?"

## Inputs (*Synthetic*)

| Fund | Annual volatility |
|---|---|
| Equity fund | 15% |
| Small-cap fund | 25% |
| Bond fund | 6% |

| Correlation | Equity | Small-cap | Bond |
|---|---|---|---|
| Equity | 1 | 0.8 | 0.1 |
| Small-cap | 0.8 | 1 | 0.0 |
| Bond | 0.1 | 0.0 | 1 |

## Walk-through

1. Covariance Σ(i, j) = ρ(i, j) σ(i) σ(j).
2. Portfolio volatility σ_p = sqrt(wᵀ Σ w).
3. Marginal (Σw)(i) / σ_p, component w(i) × marginal, percentage
   component / σ_p.
4. Check: components sum to σ_p.
5. Stress: correlations raised to 0.95 (equity–small-cap) and 0.5 (each
   with bonds).

**Hand check, equal weights (w = 1/3 each):**
σ_p² = (1/9) × [0.15² + 0.25² + 0.06² + 2(0.8 × 0.15 × 0.25) +
2(0.1 × 0.15 × 0.06) + 2(0 × 0.25 × 0.06)]
= (1/9) × [0.0225 + 0.0625 + 0.0036 + 0.06 + 0.0018 + 0] = 0.150400 / 9 =
0.016711; σ_p = **12.93%**. ✓

## Output (*Derived* from synthetic inputs)

**Equal weights** (σ_p = 12.93%, diversification ratio 1.19)

| Fund | Weight | Volatility | Marginal | Component | % of risk |
|---|---|---|---|---|---|
| Equity fund | 33.3% | 15% | 0.1377 | 4.59% | 35.5% |
| Small-cap fund | 33.3% | 25% | 0.2385 | 7.95% | **61.5%** |
| Bond fund | 33.3% | 6% | 0.0116 | 0.39% | **3.0%** |

**Alternative 40 / 20 / 40** (σ_p = 10.85%, diversification ratio 1.24)

| Fund | Weight | % of risk |
|---|---|---|
| Equity fund | 40% | 52.2% |
| Small-cap fund | 20% | 41.6% |
| Bond fund | 40% | 6.1% |

**Stressed correlations**

| Weights | σ_p normal | σ_p stressed | Bond share of risk, stressed |
|---|---|---|---|
| Equal | 12.93% | 14.29% | 8.5% |
| 40 / 20 / 40 | 10.85% | 12.25% | 12.6% |

## What to notice

- Equal money is not equal risk: one third of the capital in small-caps
  carries over 60% of the risk; the bond third carries 3%.
- The alternative weights are shown to illustrate how contributions move,
  not as a recommendation; choosing weights is a portfolio-construction
  question with the user's own constraints.
- When correlations rise, portfolio volatility rises even though no holding
  changed, and diversification benefit shrinks.
- Contributions are only as good as the assumed volatilities and
  correlations, which in practice are noisy estimates.
