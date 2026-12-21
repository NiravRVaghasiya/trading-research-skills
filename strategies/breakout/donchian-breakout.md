# Donchian channel breakout

| Field | Value |
|---|---|
| ID | donchian-breakout |
| Family | breakout |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

A close beyond the range of recent weeks shows that supply and demand have
shifted; some of these moves extend far enough to pay for many small failures.
**Falsified if** the average trade after costs is not positive out of sample,
or profits vanish when the few largest winners are removed and no reason
exists to expect such winners again.

## Scope

| Item | Value |
|---|---|
| Asset classes | Diversified futures; liquid equities or funds (long-only version) |
| Bar frequency | Daily |
| Typical holding period | Weeks |
| Universe | Fixed list chosen before testing |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLC, adjusted or correctly rolled | Daily | Highs and lows must be checked: one bad print creates a false breakout |

## Signal rules

Upper(t) = highest high of bars t−N … t−1. Lower(t) = lowest low of bars
t−N … t−1. **The current bar is excluded.** ExitLow and ExitHigh use M bars
in the same way.

**Entry (long):** flat and C(t) > Upper(t).
**Entry (short):** flat and C(t) < Lower(t) (futures version only).
**Exit (long):** C(t) < ExitLow(t), or C(t) < stop. **Exit (short):** C(t) >
ExitHigh(t), or C(t) > stop.
**Signal timing:** known after close t; earliest execution is open t+1.

## Position sizing

Risk-based: units = floor(E(t) × r / (k × ATR(20, t))), where k × ATR is the
planned stop distance.

## Portfolio constraints

Maximum weight 20% of equity per position (funds and equities); for futures,
total open risk ≤ 10% of equity and ≤ 4% within one asset class.

## Risk controls

- Initial stop = entry fill ∓ k × ATR(20) measured on the signal bar; fixed,
  checked on closes, executed at the next open.
- After a stop, a new entry needs a new breakout close.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| N | Entry channel (bars) | 20 | 20-100, step 20 | |
| M | Exit channel (bars) | 10 | N/2 | Keep tied to N to save a parameter |
| k | Stop distance (× ATR) | 2 | 1.5-3 | |
| r | Equity at risk per trade | 0.5% | 0.25%-1% | Risk choice, not optimised |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 10 bps; breakouts often fill at worse prices |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None between signals |

## Expected market regimes

Better: volatility expansion and long trends. Worse: ranges with repeated
false breakouts.

## Known weaknesses and failure conditions

- Often many small losses; long losing streaks are normal and should be
  estimated before use.
- Next-open fills after a breakout can be far from the signal close.
- If the channel includes the current bar, a close can never exceed the
  upper line: a frequent coding error.

## Benchmarks

- Buy-and-hold (long-only version) or cash (long/short futures).
- Random entries with the same exits and sizing (isolates the entry).

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Result recomputed without the three best trades.
- [ ] Extra slippage case for entry bars (at least 2× the base).

## Example configuration

N = 20, M = 10, k = 2, r = 0.5%, E = 100,000. *Synthetic:* C(t) = 52.00,
Upper(t) = 51.80 → entry. ATR(20) = 1.25 → distance 2.50; units = 500 / 2.50 =
200; value 10,400 = 10.4% of equity (under 20%). With a fill of 52.10, stop =
49.60.

## Related

- Skills: `volatility-analysis`, `support-resistance-research`, `strategy-rule-specification`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
