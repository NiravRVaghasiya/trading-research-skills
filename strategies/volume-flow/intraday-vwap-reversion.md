# Intraday VWAP reversion

| Field | Value |
|---|---|
| ID | intraday-vwap-reversion |
| Family | volume-flow |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

On days without major news, price moves far from the session's
volume-weighted average price may come from temporary order imbalance and
partly reverse. **Falsified if** the average reversion is smaller than the
bid-ask spread plus slippage.

## Scope

| Item | Value |
|---|---|
| Asset classes | Very liquid equities, index funds, index futures |
| Bar frequency | 5-minute bars, regular session |
| Typical holding period | Minutes to hours; always flat overnight |
| Universe | Short fixed list with tight spreads |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| OHLCV | 5-minute or finer | Session times and time zone known |
| Daily OHLC | Daily | Prior-day ATR(14) |
| Bid-ask spread | Intraday, or a sourced estimate | Results are meaningless without it |
| News and earnings calendar | Event | Event days are excluded |

## Signal rules

VWAP(t) is cumulative from the session open to bar t, using typical price
(H + L + C) / 3 × volume. D(t) = (C(t) − VWAP(t)) / ATR_prev, where ATR_prev is
the daily ATR(14) as of the **previous** session's close.

**Entry (long):** flat, −d_stop < D(t) < −d_in, bar closes between 30 minutes
after the open and 60 minutes before the close.
**Entry (short):** flat, d_in < D(t) < d_stop, same window (only where short
selling is allowed).
**Exit (first that occurs, at bar close t):** D(t) crosses zero; price moves
(d_stop − d_in) × ATR_prev against the entry fill; or five minutes before the
session close.
**Signal timing:** known when bar t closes; earliest execution is the open of
bar t+1.

## Position sizing

Units = floor(E × r / ((d_stop − d_in) × ATR_prev)), with E the equity at the
previous session's close.

## Portfolio constraints

One position per instrument, at most three at once; gross exposure ≤ 100% of
equity; no overnight positions.

## Risk controls

- Maximum two trades per instrument per day; stop for the day after a loss
  of 1% of equity.
- No trades on days with scheduled news for the instrument, or during halts.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| d_in | Entry distance (× ATR) | 0.50 | 0.3-0.8 | |
| d_stop | Stop reference (× ATR) | 1.00 | 0.8-1.5 | Must exceed d_in |
| r | Equity at risk per trade | 0.25% | 0.1%-0.5% | Risk choice, not optimised |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 1 bp, or the per-share fee |
| Slippage and spread (per side) | Half the quoted spread plus 1 tick per side |
| Liquidity | Order ≤ 1% of the previous bar's volume |
| Rebalancing | None; flat at session end |

## Expected market regimes

Better: quiet, two-sided sessions. Worse: trend days, when price moves away
from VWAP all day.

## Known weaknesses and failure conditions

- The expected gain is close to the size of trading costs; small errors in
  the fill assumption reverse the conclusion.
- Using the final daily VWAP or the same day's ATR is look-ahead.
- Bar data hides the order of prices within a bar; finer data may be needed
  to judge stops.

## Benchmarks

- Cash (the strategy is flat overnight).
- Same times and holding periods with random direction.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Tested with measured spreads, not only an assumed constant.
- [ ] Results by time of day and by trend versus range days.

## Example configuration

Defaults. *Synthetic:* VWAP = 101.20, C = 100.10, ATR_prev = 2.00 → D = −0.55:
between −1.00 and −0.50 → buy at the next bar's open. Stop distance = 0.50 ×
2.00 = 1.00; with E = 100,000 and r = 0.25%, units = 250.

## Related

- Skills: `volume-analysis`, `market-calendar-sessions`, `timestamp-integrity`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
