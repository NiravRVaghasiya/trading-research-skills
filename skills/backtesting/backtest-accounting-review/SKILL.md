---
name: backtest-accounting-review
description: Checks that the money in a backtest adds up - cash, units, cost basis, realised and unrealised profit, fees, dividends, splits, short sales, margin and currency - by rebuilding the ledger from its trades and testing identities that must hold on every date. Use when a user asks "is this equity curve right?", "check my backtest's P&L", sees unexplained jumps, or has trades and an equity curve that disagree. Not for judging whether the strategy is good, whether fills were realistic (execution-assumptions) or for tax or audit accounting.
license: MIT
metadata:
  version: "0.1.2"
---

# Backtest Accounting Review

Produces a **reconciliation**: does each change in equity follow from a trade,
a price move, a cash flow or a cost? Accounting errors are quiet. A dividend
counted twice or a short sale treated as free cash can raise a result for
years without looking wrong.

**Never broken:** an unexplained difference is reported with its size. It is
never absorbed as "rounding" unless shown to be rounding.

## When to use

- Before trusting any backtest with a ledger or trade list.
- Equity jumps on a day without trades or large price moves.
- Two tools give different results for the same rules.

## When not to use

- Only summary statistics exist → request the trades; otherwise use the
  plausibility checks and say that no reconciliation was possible.
- Statistical robustness → `bootstrap-confidence-intervals`; a full review →
  `backtest-audit`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Trades: date, instrument, side, units, price, fees | Ask; without them only plausibility checks remain |
| Starting cash and reported equity | Ask |

### Optional

| Input | What it improves |
|---|---|
| Daily positions, cash, closing prices | Daily instead of start-to-end checks |
| Dividends, splits, interest, borrow fees, exchange rates | Explains remaining differences |

### Data requirements and alternatives

- **Code or spreadsheet:** rebuild the whole ledger.
- **Neither:** check the first five, the last five and the five largest trades
  by hand, and state the coverage.
- **No file access:** the user pastes trades and equity at a few dates.
- **No browsing:** not needed; fees, calendars and benchmark data come from
  the user or are labelled *Estimated*.

## Workflow

1. **Record conventions:** price type (traded, split-adjusted, total return),
   currency, day basis, cost-basis method.
2. **Rebuild units** per instrument from trades; compare with reported
   positions.
3. **Rebuild cash** line by line.
4. **Mark to market** and compute equity; compare with the reported curve.
5. **Test the identities** (Methods) on every date, or on the sample.
6. **Split profit** into realised, unrealised, income and costs.
7. **Check the special cases:** dividends, splits, shorts, leverage, currency,
   delistings.
8. **Check feasibility:** negative cash, gross exposure above the limit, units
   not whole where they must be, trades on closed days.
9. **Classify each difference:** explained, rounding, error, unknown; show the
   effect on final equity.

**Stop and ask the user when:** the price type cannot be determined, or the
unexplained difference exceeds 0.1% of equity.

## Methods and decision criteria

**Identities**

```text
Units(t)   = Units(t−1) + bought − sold                      (adjusted for splits)
Cash(t)    = Cash(t−1) − buys + sells − fees + income − financing
Equity(t)  = Cash(t) + Σ Units × Close              (short positions: units < 0)
ΔEquity(t) = Σ Units(t−1) × ΔClose + trade-day difference + income − costs
Final equity − deposits = realised + unrealised + income − costs not in basis
```

Trade-day difference = units bought × (close − fill), or units sold × (fill −
close).

*Synthetic example.* Start 10,000. Buy 100 at 50, fee 5: cash 4,995. Close 52:
equity 4,995 + 5,200 = 10,195. Sell 40 at 53, fee 5: cash 7,110. Close 53:
equity 7,110 + 60 × 53 = 10,290. Check: realised 40 × 3 = 120, unrealised 60 × 3
= 180, fees −10 → 290. ✓

| Special case | Correct treatment | Typical error |
|---|---|---|
| Cash dividend | Units held before the ex-date × dividend added to cash; price series **not** dividend-adjusted | Adjusted prices **and** cash: counted twice |
| Split | Units × ratio, price ÷ ratio, equity unchanged | Jump in equity on the split date |
| Short sale | Proceeds are collateral, the liability rises with price, dividends are **paid** | Proceeds reinvested freely |
| Leverage | Borrowed cash is negative cash with interest | Interest omitted |
| Foreign currency | Units × price × exchange rate; convert trade cash at that day's rate | One rate for the whole period |
| Delisting | Exit at a stated final value | Position vanishes or stays at the last price |
| Back-adjusted futures | Profit = price change × multiplier × contracts | Percentage returns on adjusted levels |

**Plausibility checks from a summary only:** final ÷ start equity against
compounded period returns; trades × average profit against total profit;
traded value × cost rate against total fees.

| Result | Rule (default) |
|---|---|
| Reconciled | All identities hold within rounding on all dates checked |
| Reconciled with exceptions | Differences explained and below 0.1% of equity |
| Not reconciled | Any unexplained difference above that: do not rely on the result |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State the share of trades and dates covered by the check.
- Look-ahead: sizes must follow from equity known when the order was made, not
  after the fill day.
- Never correct the source ledger. Deliver a separate rebuilt version and a
  list of differences.

## Output

1. **Result** from the table, with coverage.
2. **Conventions** found or assumed.
3. **Identity checks:** identity, dates tested, largest difference.
4. **Profit split:** realised, unrealised, income, costs.
5. **Exceptions:** date, size, cause, effect on final equity.
6. **Feasibility findings.**
7. **Not checked and limitations.**

## Limitations and failure conditions

- A ledger can reconcile perfectly and still contain impossible fills or
  look-ahead.
- Without daily positions, offsetting errors can hide.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `event-driven-backtest`, `corporate-action-adjustments`,
  `return-calculation`, `transaction-cost-modelling`
- Worked example: `examples/backtesting/breakout-ledger-synthetic.md`
