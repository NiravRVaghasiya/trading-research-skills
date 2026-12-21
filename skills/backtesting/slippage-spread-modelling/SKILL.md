---
name: slippage-spread-modelling
description: Estimates the hidden costs of trading for a backtest - bid-ask spread, slippage between decision and fill, and market impact as orders grow - from quotes, past fills or price and volume data, and turns them into a cost per side, a stress case and a capacity limit. Use when a user asks "how much slippage should I assume?", "what is the spread cost?", "how big can this strategy get?" or uses one fixed slippage number for every instrument. Not for commissions, taxes or financing (transaction-cost-modelling) or for choosing the fill time (execution-assumptions).
license: MIT
metadata:
  version: "0.1.0"
---

# Slippage and Spread Modelling

Produces an **implicit-cost estimate** per side in basis points, by instrument
or liquidity group, with the evidence behind it, a stressed value and the order
size at which impact overtakes the expected gain. These costs never appear on
a statement, so backtests often leave them out.

**Never broken:** an assumed number is labelled *Estimated* and is never
presented as measured.

## When to use

- Setting slippage for a backtest.
- Judging whether a strategy still works at larger size.
- Comparing assumed with actual fills.

## When not to use

- Fees, tax, borrow, financing → `transaction-cost-modelling`.
- Whether an order would fill at all → `execution-assumptions`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Instruments and order type | Ask |
| Order size, or capital and number of positions | Ask; else give spread only and mark impact *Unavailable* |

### Optional (best evidence first)

| Input | What it improves |
|---|---|
| Own fills with decision time and price | Direct measurement |
| Bid and ask quotes at trading times | Direct spread |
| Daily OHLCV | Rough estimates and volume limits |

### Data requirements and alternatives

- Formulas, including spreadsheet versions, are in
  `references/cost-estimators.md`.
- **No code:** spread and square-root impact need only a calculator.
- **No file access:** the user states typical bid, ask, volume and size.
- **No browsing or data:** use the placeholder table below, labelled
  *Estimated*, and make the 2× case the headline.

## Workflow

1. **Separate three parts:** half the spread; delay (price moves between
   decision and fill); impact (your order moves the price).
2. **Use the best evidence available** in the order listed above.
3. **Estimate the spread** at the time of day traded. Spreads are often wider
   near the open and around news.
4. **Estimate impact** from order size, daily volume and volatility.
5. **Group instruments** by liquidity; do not use one number for all.
6. **Add up per side** without counting twice: a fill modelled at the ask
   already contains the half spread.
7. **Stress:** 2× in normal conditions; 3× or more for stops, breakouts and
   crisis days.
8. **Find capacity:** the size where impact reaches the allowed cost.
9. **Compare** with real or paper fills when available, and update.

**Stop and ask the user when:** orders exceed 5% of daily volume, or the
instrument has days without trades.

## Methods and decision criteria

```text
Half spread (bps)   = (ask − bid) / 2 / mid × 10,000
Measured slippage   = side × (fill − reference price) / reference × 10,000
                      side = +1 for buys, −1 for sells; positive = cost
Impact (rough)      ≈ Y × σ_day × √(order size / daily volume)
```

Y is of order 1 and must be fitted to real fills; take 1 as a placeholder. The
square-root shape is an empirical regularity with wide error, unreliable for
very small or very large orders.

**Impact with Y = 1 and σ = 2% a day (*Derived*)**

| Order ÷ daily volume | 0.1% | 1% | 5% | 10% |
|---|---|---|---|---|
| Impact (bps) | 6 | 20 | 45 | 63 |

**Placeholders when nothing else exists (per side, spread plus delay, small
orders; *Estimated*, replace them)**

| Group | Base | Stress |
|---|---|---|
| Most liquid index funds and futures | 1-3 bps | 10 bps |
| Large liquid stocks | 3-10 bps | 20 bps |
| Mid-size stocks | 10-25 bps | 60 bps |
| Small or thinly traded stocks | 30-100+ bps | Test feasibility first |

**Order types:** market and stop orders pay spread and delay. Limit orders may
save the spread but miss trades, mostly the ones that moved favourably; model
the missed trades instead of setting cost to zero.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: estimate spread and volume from data before the trade date.
- Survivorship: today's spreads are narrower than in many earlier periods;
  scale the past up, or state the flattering effect.
- Averages hide the tail. Report a high percentile as well as the mean if
  fills exist.
- Never use a wider model in weak periods only because the result was bad, or
  the reverse.

## Output

1. **Recommended cost per side** by group: base and stress, with labels.
2. **Breakdown:** half spread, delay, impact.
3. **Evidence:** source, period, number of observations.
4. **Capacity:** largest order and capital at the allowed cost.
5. **Effect on the strategy:** cost per round trip against average gross gain
   per trade.
6. **Not measured, limitations, how to improve the estimate.**

## Limitations and failure conditions

- Estimates from daily bars are noisy and can be negative; treat that as "not
  estimable", not as zero cost.
- Impact from several orders over days accumulates and is not covered by the
  one-order formula.
- In a crisis, liquidity can vanish: no constant covers that case.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `transaction-cost-modelling`, `execution-assumptions`,
  `volatility-estimation`, `volume-analysis`
