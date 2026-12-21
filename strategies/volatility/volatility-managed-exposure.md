# Volatility-managed exposure

| Field | Value |
|---|---|
| ID | volatility-managed-exposure |
| Family | volatility |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

Volatility is partly predictable from its recent past, while average returns
have not risen in proportion in some published samples. Holding less when
volatility is high may therefore improve return per unit of risk. **Falsified
if** the managed version does not improve the out-of-sample Sharpe ratio after
costs compared with constant exposure of the same average size.

## Scope

| Item | Value |
|---|---|
| Asset classes | Broad equity index, or any existing strategy's return stream |
| Bar frequency | Daily estimate, weekly decision |
| Typical holding period | Continuous; only exposure changes |
| Universe | One instrument or portfolio |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return series | Daily | Including stressed periods |
| Cash and borrowing rates | Daily or monthly | Financing matters above 100% exposure |

## Signal rules

This strategy has no directional signal: it is always long and changes only
its size.

Volatility estimate: σ²(t) = λ × σ²(t−1) + (1 − λ) × r(t)², from daily log
returns up to close t, seeded with the variance of the first 60 returns;
annualized with √252.

**Entry (long):** on the first decision day after warm-up.
**Entry (short):** not used.
**Exit:** none; exposure is adjusted.
**Signal timing:** σ(t) is known after the week's final close; earliest
execution is the next session's open.

## Position sizing

Target weight w*(t) = min(w_max, σ_target / σ(t)). Trade only if |w*(t) −
current weight| > band; then trade to w*(t).

## Portfolio constraints

w_max = 100% by default (no leverage). Values above 100% need an explicit
financing cost and are a user decision.

## Risk controls

- σ(t) has a floor of 5% annualized.
- Exposure falls only **after** volatility rises: the first shock is taken in
  full. Report the loss on the five worst days.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| σ_target | Annualized target | 12% | 8%-15% | Sets risk level; do not optimise for return |
| λ | Decay | 0.94 | 0.90-0.97 | |
| band | No-trade band (weight) | 10 points | 0-20 points | Trades accuracy for lower costs |
| w_max | Maximum weight | 100% | 100%-150% | |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps |
| Liquidity | Order ≤ 1% of 20-day average daily value |
| Rebalancing | Weekly check with no-trade band |

## Expected market regimes

Better: volatility that rises and stays high during declines. Worse: sudden
crashes from calm markets, and fast rebounds while volatility is still high.

## Known weaknesses and failure conditions

- σ_target set with full-sample knowledge is look-ahead; choose it in
  advance or from the training period only.
- With w_max = 100% the strategy holds less than the benchmark on average, so
  a lower drawdown alone proves nothing.
- Many funds use similar rules and may sell at the same time.

## Benchmarks

- Constant exposure equal to the strategy's average weight, rest in cash.
- Buy-and-hold of the same instrument.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Compared at equal average exposure, and at equal realized volatility.
- [ ] Turnover and financing cost reported separately.

## Example configuration

Defaults. *Synthetic:* σ(t) = 18% → w* = 12 / 18 = 66.7%. Current weight 80%:
the difference of 13.3 points exceeds the 10-point band → sell 13.3% of equity at
the next open.

## Related

- Skills: `volatility-estimation`, `risk-adjusted-performance`, `strategy-comparison`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Moreira, A. and Muir, T. (2017). "Volatility-Managed Portfolios." *Journal of Finance*, 72(4), 1611-1644.
