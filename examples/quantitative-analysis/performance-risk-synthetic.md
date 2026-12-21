# Performance and risk profile of 24 synthetic monthly returns

| Field | Value |
|---|---|
| Demonstrates | Skills `return-calculation`, `risk-adjusted-performance`, `correlation-beta-analysis`, `var-cvar-estimation`, `return-distribution-analysis` (0.1.0) |
| Data | **Synthetic.** 24 monthly returns for a made-up "Strategy" and "Benchmark", written to one decimal place |
| Key assumptions | Risk-free rate 3% a year, constant (monthly (1.03)^(1/12) − 1 = 0.2466%); P = 12; returns treated as hypothetical, not a track record |
| How figures were produced | Python script; key figures re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well. The returns are invented.

## Scenario

"Here are two years of monthly returns for my strategy and its benchmark.
How good is it, risk-adjusted?"

## Input data (*Synthetic*, % per month)

| Month | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Strategy | 2.1 | −1.4 | 3.0 | 0.8 | −2.6 | 1.9 | 0.4 | −0.7 | 2.8 | −4.9 | 1.2 | 2.2 |
| Benchmark | 1.5 | −0.8 | 2.2 | 1.0 | −2.1 | 1.4 | 0.9 | −0.3 | 1.8 | −3.9 | 0.8 | 1.6 |

| Month | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Strategy | 0.6 | −1.8 | 3.4 | 1.1 | −0.9 | −3.2 | 2.5 | 0.3 | 1.7 | −1.1 | 2.0 | 0.9 |
| Benchmark | 0.9 | −1.2 | 2.6 | 0.5 | −0.4 | −2.7 | 1.9 | 0.6 | 1.2 | −0.6 | 1.4 | 0.7 |

## Walk-through

1. **Label:** hypothetical returns; the user says they come from a backtest,
   so every figure below is a **simulated** result.
2. **Returns** (`return-calculation`): cumulative by compounding; CAGR =
   1.102517^(12/24) − 1.
3. **Drawdowns, ratios, uncertainty** (`risk-adjusted-performance`).
4. **Beta and alpha** (`correlation-beta-analysis`), excess-return
   regression.
5. **Tail risk** (`var-cvar-estimation`), historical with the inclusive
   percentile convention, and parametric normal.
6. **Shape** (`return-distribution-analysis`).

**Hand check, max drawdown:** wealth peaks at 1.0632 after month 9; month 10
returns −4.9%, wealth 1.0632 × 0.951 = 1.0111; drawdown 1.0111 / 1.0632 − 1
= −4.90%; wealth first exceeds 1.0632 again in month 15 (1.0682). ✓

**Hand check, historical VaR 95%:** sorted lowest returns −4.9%, −3.2%,
−2.6%. Inclusive percentile at 5% sits at rank 1 + 0.05 × 23 = 2.15:
−3.2% + 0.15 × (−2.6% − (−3.2%)) = −3.11% → VaR 3.11%. ✓

## Output (all values *Derived* from synthetic inputs; simulated)

| Measure | Strategy | Benchmark / note |
|---|---|---|
| Cumulative return (24 months) | 10.25% | 9.07% |
| CAGR | 5.00% | 4.44% |
| Annualized volatility (sample SD × √12) | 7.35% | 5.56% |
| Sharpe ratio (annualized, rf 3%) | 0.30 | — |
| Sharpe 95% interval (Lo 2002, iid) | −1.09 to 1.69 | Standard error 0.71 |
| Sortino (MAR 0) | 1.04 | — |
| Sortino (MAR = rf) | 0.41 | Comparable with Sharpe's hurdle |
| Maximum drawdown | −4.90% | Peak month 9, trough month 10, recovered month 15 |
| Calmar (24 months, not the usual 36) | 1.02 | — |
| Beta vs benchmark (excess returns) | 1.31 | SE 0.04 |
| Alpha | 0.015% per month (≈ 0.18% a year) | SE 0.070%; t = 0.21 |
| Correlation / R² | 0.988 / 0.975 | — |
| Tracking error / information ratio | 2.05% / 0.32 | — |
| VaR 95%, 1 month: historical / normal | 3.11% / 3.06% | Historical tail holds only 2 observations |
| CVaR 95%: historical / normal | 4.05% / 3.94% | — |
| Skewness / excess kurtosis (population) | −0.77 / −0.05 | — |
| Jarque–Bera | 2.39, p = 0.30 | Normality not rejected (low power at n = 24) |
| Lag-1 autocorrelation | −0.41 | Band ±0.40 at n = 24: borderline |

**Interpretation, as the skills would report it.**
- The strategy beat the benchmark by about 1.2 percentage points over 24
  months, but with a beta of 1.31 and R² of 0.975 it behaves like a
  leveraged version of the benchmark. Alpha is indistinguishable from zero
  (t = 0.21).
- The Sharpe ratio's 95% interval runs from about −1.1 to 1.7: two years
  of monthly data cannot distinguish this strategy from one with no
  risk-adjusted edge.
- The "Sortino of 1.04" looks much better than the Sharpe of 0.30 only
  because it uses a 0% hurdle. With the same hurdle as Sharpe it is 0.41.
- Tail estimates rest on two observations; they are illustrative only.
- Borderline negative autocorrelation means √12 annualization may overstate
  volatility; with 24 observations this cannot be settled.

## What to notice

- Every headline number changed materially with a convention (hurdle,
  window, percentile rule) or came with an interval wide enough to include
  "no edge".
- A good-looking cumulative return was mostly benchmark exposure with
  extra beta.
- "Not rejected" normality is a statement about the test's power, not
  evidence that returns are normal.
