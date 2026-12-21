---
name: execution-assumptions
description: Defines and reviews how a backtest turns signals into fills - signal and order timing, order types, stop-loss and take-profit handling, gaps, partial fills, liquidity limits, auctions, halts and short-sale availability - and rates each assumption as conservative, neutral or optimistic. Use when a user asks "what fill price should I assume?", "can I use the close?", "how do I model stops?" or when a backtest's fills look too good. Not for the size of fees (transaction-cost-modelling) or of spread and impact (slippage-spread-modelling), or for placing real orders.
license: MIT
metadata:
  version: "0.1.0"
---

# Execution Assumptions

Produces an **execution model in words**: for each order, when it is sent,
when and at what reference price it fills, how much can fill, and what happens
when it cannot. Costs are added afterwards. Many "profitable" strategies are
only a generous fill assumption.

**Never broken:** a signal based on a completed bar is not executed earlier in
that bar. Any exception must name how the order could really have been placed.

## When to use

- Writing the execution section of a strategy or backtest plan.
- Reviewing fills that look too good.
- Deciding how to treat stops, targets and gaps.

## When not to use

- Fees, taxes, financing → `transaction-cost-modelling`.
- Spread and market impact in basis points → `slippage-spread-modelling`.
- Routing or sending actual orders → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| Signal definition and bar type | Ask |
| Market and instrument type | Ask; sessions, auctions and shorting rules differ |

### Optional

| Input | What it improves |
|---|---|
| Order size and typical volume | Liquidity limits |
| Broker's order types | Feasible assumptions |
| Actual past fills | Replaces assumptions with evidence |

### Data requirements and alternatives

- A description is enough to write the model; OHLCV bars allow the fill checks
  in step 6. **No code:** test ten trades by hand. **No file access:** the user
  pastes those bars.
- **No browsing:** exchange rules are *User-provided* or flagged to confirm.

## Workflow

1. **Write the timeline** with clock times: last data used, signal computed,
   order sent, earliest fill.
2. **Choose the reference price** from the table in Methods.
3. **Define order behaviour:** type, validity, partial fills, what cancels it.
4. **Define exits:** stop and target levels, checked on close or intrabar, gap
   treatment, priority.
5. **Set the liquidity limit:** maximum share of bar volume, and what happens
   to the rest.
6. **Check against data:** is every fill inside that bar's low-high range? Is
   there volume? Was the market open?
7. **Cover the exceptions:** halt, limit-up or limit-down, missing bar, early
   close, unavailable borrow, corporate action between signal and fill.
8. **Rate each assumption** conservative, neutral or optimistic.
9. **Define the stress version:** one bar later, or the worse of two
   reference prices.

**Stop and ask the user when:** the strategy depends on trading at the same
close that gives the signal, or on limit orders always filling.

## Methods and decision criteria

| Reference price | When reasonable | Rating |
|---|---|---|
| Next bar's open | Default for daily signals; small orders | Neutral |
| Next bar's average price (VWAP or (H+L+C)/3) | Order spread through the session | Neutral; the bar formula is an approximation |
| Next close | Closing-auction orders | Neutral |
| Same close as the signal | Only with a signal computed before the auction deadline from a near-final price | Optimistic |
| Signal bar's open, or mid-bar price | Never for a completed-bar signal | Invalid |
| Best price of the bar | Never | Invalid |

| Exit topic | Default | Why |
|---|---|---|
| Stop, checked on closes | Fill at next open | Matches close-based signals |
| Stop, resting in the market | min(open, stop), then slippage | Gaps fill worse than the stop |
| Target (limit) | Fill only if price trades **through** it | A touch may not reach the front of the queue |
| Stop and target in one bar | Stop first | Bar data cannot show the order |
| Trailing stop | Use the level known before the bar opens | The same bar's high may follow its low |

**Liquidity defaults:** order at most 1% of 20-day average daily volume, and at
most 5% of the fill bar's volume. The remainder is cancelled for entries and
carried to the next bar for exits. Bar volume is known only afterwards: use it
to limit fills, never to choose trades.

**Shorts:** assume unavailable if no borrow information exists for small or
newly listed names; otherwise charge a fee and allow for recall.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: compare the order time with every input's publication time.
- Opening prints can be unrepresentative: check the open against the first
  minutes' average where data exists.
- Adjusted prices are not traded prices. Check stops, ticks and units on
  traded prices.
- Never describe a simulated fill as an executed order.

## Output

1. **Timeline** with times and time zone.
2. **Execution table:** event, order type, reference price, limits, exception
   handling, rating.
3. **Exit handling,** with gap and same-bar rules.
4. **Fill checks** performed and their result.
5. **Stress version.**
6. **Most optimistic assumption** and its likely effect.
7. **Open questions and limitations.**

## Limitations and failure conditions

- Fills depend on order size, speed and market state, which bars do not show.
- Past actual fills are better evidence than any rule, but only for similar
  sizes and conditions.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `slippage-spread-modelling`, `transaction-cost-modelling`,
  `event-driven-backtest`, `market-calendar-sessions`
- Shared fill conventions: `strategies/README.md`
