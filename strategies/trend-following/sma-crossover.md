# Moving-average crossover

| Field | Value |
|---|---|
| ID | sma-crossover |
| Family | trend-following |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

When the average of recent prices rises above a longer average, an upward
move is already under way; if trends persist longer than the averages' lag,
following the cross captures part of the remainder. **Falsified if** the
average trade after costs is not positive out of sample, or only isolated
parameter pairs work.

## Scope

| Item | Value |
|---|---|
| Asset classes | Liquid equities, index funds, futures, major currency pairs |
| Bar frequency | Daily close |
| Typical holding period | Weeks to months |
| Universe | One instrument, or a fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Open and close, adjusted | Daily | At least S + 1 bars before the first signal; ideally 10+ years |

## Signal rules

Let F(t) = SMA(fast, t) and S(t) = SMA(slow, t), both from closes up to t.

**Entry (long):** flat, F(t) > S(t) and F(t−1) ≤ S(t−1).
**Entry (short):** not used in this version.
**Exit:** long, and F(t) ≤ S(t).
**Signal timing:** known after close t; earliest execution is open t+1.

If F is already above S on the first bar where both exist, there is **no
entry**: the strategy waits for an observed cross.

## Position sizing

Fixed fraction: units = floor(E(t) × w / C(t)), with w = 100% for a single
instrument or 1/K for a list of K.

## Portfolio constraints

Long only, no leverage, at most one position per instrument.

## Risk controls

- The opposite cross is the only exit; no price stop. Adding one creates a
  different strategy that needs its own ID.
- No new entry within `fast` bars of an unresolved data defect.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| fast | Short SMA length (bars) | 50 | 10-60, step 10 | Must be < slow |
| slow | Long SMA length (bars) | 200 | 100-250, step 25 | Require slow ≥ 2 × fast |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 5 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None between signals |

## Expected market regimes

Better: persistent directional moves longer than the slow average. Worse:
ranges, where crosses reverse quickly (whipsaw).

## Known weaknesses and failure conditions

- Enters and exits late by construction.
- Often a low win rate with a few large winners carrying the result; check
  how much depends on the best one to three trades.
- The 50/200 pair is famous, so its past results are already selected.

## Benchmarks

- Buy-and-hold of the same instrument from the first bar on which the
  strategy could have traded.
- Constant mix at the strategy's average exposure.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Result recomputed without the three best trades.

## Example configuration

fast = 50, slow = 200, w = 100%. A full calculation with fast = 3 and slow =
8 on 40 synthetic bars, including fills and costs, is in
[sma-crossover-synthetic.md](../../examples/strategy-research/sma-crossover-synthetic.md).

## Related

- Skills: `trend-analysis`, `strategy-rule-specification`, `parameter-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Brock, W., Lakonishok, J. and LeBaron, B. (1992). "Simple Technical Trading Rules and the Stochastic Properties of Stock Returns." *Journal of Finance*, 47(5), 1731-1764.
