---
name: transaction-cost-modelling
description: Builds the full cost model for a backtest or strategy - commissions, exchange fees, taxes, currency conversion, financing and short-borrow fees, combined with spread and slippage estimates - then computes annual cost drag, break-even cost and the turnover a strategy can afford. Use when a user asks "what costs should I include?", "does this survive fees?", "how much turnover is too much?" or shares a backtest with zero or unclear costs. Not for estimating spread and market impact themselves (slippage-spread-modelling) or for tax advice.
license: MIT
metadata:
  version: "0.1.0"
---

# Transaction-Cost Modelling

Produces a **cost model and cost verdict**: each cost with its basis and
source, total drag per year, and the cost level at which the strategy stops
being worthwhile. Costs are one of the few parts of a backtest that can be
known fairly well in advance, and high turnover makes them decisive.

**Never broken:** no cost is silently zero. An omitted cost is listed with the
reason.

## When to use

- Setting costs in a backtest plan.
- Checking whether a gross result survives.
- Comparing strategies with different turnover.

## When not to use

- Estimating spread or impact → `slippage-spread-modelling`.
- When and where an order fills → `execution-assumptions`.
- Personal tax questions → a tax professional.

## Inputs

### Required

| Input | If missing |
|---|---|
| Instrument, market, currency | Ask |
| Turnover or trade list | Ask; or express the result per trade only |

### Optional

| Input | What it improves |
|---|---|
| Broker fee schedule | Replaces *Estimated* placeholders |
| Trade sizes | Fixed and minimum fees |
| Spread and slippage estimate | Complete total |
| Leverage, short positions, holding time | Financing and borrow |

### Data requirements and alternatives

- A calculator is enough. **Spreadsheet or code** helps with trade lists. **No
  file access:** the user states average size, price and number of trades.
- **No browsing:** do not quote a broker's current fees from memory; ask for
  them or use labelled placeholders.

## Workflow

1. **List cost types** from the table in Methods; mark each as applies, does
   not apply or unknown.
2. **Find the basis** of each: per share, per order, per value, per day, with
   minimums. Record source and date.
3. **Convert to basis points** of traded value at the user's typical order
   size.
4. **Add spread and slippage** per side.
5. **Add holding costs** per day: financing, borrow, fund fees if not already
   in the price.
6. **Compute annual drag** and the share of gross return it consumes.
7. **Compute break-even cost** and the margin of safety.
8. **Stress:** 2× and 3× costs; small-account case if minimum fees matter.
9. **Give the verdict** and the most uncertain component.

**Stop and ask the user when:** the verdict depends on a fee they could look
up, or tax treatment would decide the outcome.

## Methods and decision criteria

| Cost | Basis | Note |
|---|---|---|
| Commission | Per share, per order or % | Minimums dominate small orders |
| Exchange, clearing, regulatory fees | Per share or % | Often charged on sells only |
| Transaction tax or stamp duty | % of value, often one side | Depends on market and instrument |
| Spread and slippage | % per side | From `slippage-spread-modelling`, or *Estimated* |
| Currency conversion | % per conversion | Twice per round trip if not hedged |
| Financing | Annual rate × borrowed amount × days / day basis | 360 or 365: state it |
| Short borrow | Annual fee × short value × days / day basis | Can change daily |
| Futures roll | Two sides per roll | Include spread |

```text
Cost in bps        = cost / (units × price) × 10,000
Traded value       = Σ |trade value| over a year ÷ average equity     (buys + sells)
Annual drag        = traded value × cost per side + holding costs
Break-even per side = gross annual excess return ÷ traded value
Safety margin      = break-even ÷ assumed cost per side
```

*Synthetic* checks: 500 shares at 40.00 with 0.005 per share = 2.50 on 20,000 =
1.25 bps. Traded value of 12× equity at 10 bps per side → drag of 1.2% a year.
Short 20,000 at 3% for 10 days (360 basis) = 16.67. Borrowing 50,000 at 6% for
30 days = 250.

| Safety margin (default) | Reading |
|---|---|
| ≥ 3 | Costs are unlikely to decide the outcome |
| 1.5-3 | Sensitive: spread and slippage estimates need evidence |
| 1-1.5 | Fragile |
| < 1 | Does not cover its costs |

**Fixed fees:** a flat fee F on order value V costs F / V. Show the smallest
order at which the assumed bps holds.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Give the date and source of each fee; schedules change. Applying today's
  low fees to old data flatters the past; note it.
- Avoid counting twice: the spread is already paid if fills are modelled at
  bid and ask.
- Show gross and net results together.
- Never suggest that taxes are covered unless they were modelled.

## Output

1. **Verdict** with safety margin.
2. **Cost table:** item, basis, value, bps, label, source and date.
3. **Per-trade cost** at the user's typical order, and round trip.
4. **Annual drag** and share of gross return.
5. **Break-even cost** and stress cases.
6. **Omitted costs** and why.
7. **Limitations.**

## Limitations and failure conditions

- Costs rise when markets are stressed, which is often when strategies trade
  most.
- Percentages from small orders do not apply to large ones.
- Break-even uses the backtest's gross return, which may itself be inflated.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `slippage-spread-modelling`, `execution-assumptions`,
  `signal-evaluation`, `backtest-reporting`
