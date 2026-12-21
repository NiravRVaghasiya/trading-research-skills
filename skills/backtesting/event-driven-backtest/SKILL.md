---
name: event-driven-backtest
description: Simulates a trading strategy bar by bar with orders, fills, cash, positions, stops, take-profits and limits processed in a fixed order, producing a trade ledger and equity curve that can be checked line by line. Use when a strategy has stop losses, targets, limit orders, position limits or competing signals for the same cash, when a user asks for a realistic or step-by-step backtest, or to verify a vectorized result. Not for planning the test (backtest-design), quick column calculations (vectorized-backtest) or sending real orders, which this bundle never does.
license: MIT
metadata:
  version: "0.1.1"
---

# Event-Driven Backtest

Produces a **ledger**: each signal, order, fill, fee and cash balance in time
order, plus the equity curve built from it. The simulation sees one bar at a
time, so using future data becomes harder, and every result can be traced to
its trades.

**Never broken:** events inside a bar follow one fixed order, set before the
run. When a bar cannot show which price came first, the less favourable order
is assumed.

## When to use

- Stops, targets, limit orders or time exits.
- Several instruments sharing cash or risk limits.
- Confirming a promising vectorized result.

## When not to use

- A single long/flat rule with open or close fills → `vectorized-backtest` is
  simpler.
- Fill rules undecided → `execution-assumptions` first.
- Live or broker-connected trading → outside this bundle.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy rules and backtest plan | Stop; write them first |
| OHLC bars (volume for liquidity limits) | Closes only: intrabar stops cannot be simulated; say so |
| Fill, cost and sizing rules | Use the defaults below and list them as assumptions |

### Optional

| Input | What it improves |
|---|---|
| Finer bars | Resolves stop-or-target order |
| Corporate actions, borrow data, calendar | Realistic cash flows and tradable days |

### Data requirements and alternatives

- **Can run code:** write a short, plain loop in the order below. Keep it in
  the user's files as a one-off calculation; no package is needed.
- **Spreadsheet:** one row per bar with state columns; practical for one
  instrument.
- **Neither:** by hand for up to about 30 bars and a few trades, every line
  shown. For more, deliver the event order and ledger layout, and say that the
  simulation was not run.
- **No file access:** the user pastes the bars.
- **No browsing:** not needed; fees, calendars and benchmark data come from
  the user or are labelled *Estimated*.

## Workflow

1. **Set the initial state:** cash, no positions, no orders, equity = cash.
2. **For each bar, process in this order:**
   1. Corporate actions and cash flows effective today: splits, dividends,
      interest, borrow fees.
   2. Orders waiting for the open: exits first, then entries. Recheck cash
      and limits at the actual open price.
   3. Intrabar stops and limits, including for positions opened today
      (Methods).
   4. Mark positions at the close; compute equity.
   5. Compute signals from data up to this close.
   6. Create orders for the next bar, sized with this close's equity.
3. **Record every event** in the ledger, including rejected and cancelled
   orders with the reason.
4. **At the end,** mark open positions at the last close and list them as open.
5. **Reconcile** (Methods). Do not report a result that fails.
6. **Trace** at least one entry, one signal exit and one stop against the raw
   bars.
7. **Run the planned variants** and deliver.

**Stop and ask the user when:** both stop and target lie inside many bars and
the choice of order changes the conclusion, or the reconciliation fails.

## Methods and decision criteria

**Fills (long side; mirror for shorts)**

| Order | Triggered when | Fill before slippage |
|---|---|---|
| Market at open | Always, if the instrument trades | O(t) |
| Stop sell at S | L(t) ≤ S | min(O(t), S): a gap below fills at the open |
| Limit sell (target) at T | H(t) ≥ T; stricter: H(t) > T | max(O(t), T) |
| Limit buy at B | L(t) ≤ B; stricter: L(t) < B | min(O(t), B) |
| Stop buy at B | H(t) ≥ B | max(O(t), B) |
| Stop **and** target inside one bar | L(t) ≤ S and H(t) ≥ T | Stop first, unless O(t) ≥ T (then the target, at the open) |

Slippage then worsens market and stop fills. Limit fills get no slippage but
may not fill at all; the stricter trigger allows for that.

For limit or stop **entries**, the same bar's low or high may have come before
the fill. Assume that the stop was hit if L(t) ≤ S, and count such cases.

**Reconciliation (all must hold at every bar)**

```text
equity = cash + Σ units × close
change in equity = Σ units held × price change + cash flows − costs
units held = units bought − units sold          cash ≥ 0 unless borrowing is allowed
final equity − initial equity = Σ closed-trade profit + open profit + cash flows
```

**Compare with a vectorized run** where possible: for the same simple rule,
zero cost and full investment, results must agree except for unit rounding.
Explain any other gap.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: order size uses the equity and prices known when the order was
  made, not the fill bar's close.
- A signal from a completed bar is never filled earlier in that bar.
- Count ambiguous bars. If they exceed 5% of trades, show best-case and
  worst-case results.
- Delisted holdings leave at a stated final value, never by disappearing.
- Label the output as a historical simulation.

## Output

1. **Result summary** with period, trades and net return.
2. **Event order and fill rules used.**
3. **Ledger:** date, event, instrument, units, price, fee, cash, reason.
4. **Trade list:** entry, exit, units, profit, exit type, bars held.
5. **Equity curve** or table.
6. **Reconciliation result** and traced trades.
7. **Ambiguous bars, rejected orders, open positions.**
8. **Limitations.**

## Limitations and failure conditions

- Daily bars hide the path within the day; results that depend on it are
  estimates.
- More detail is not more truth: fills remain assumptions.
- If nothing could be executed in this host, say that no simulation was run
  and give no performance figure.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `execution-assumptions`, `backtest-accounting-review`,
  `vectorized-backtest`, `backtest-reporting`
- Worked example: `examples/backtesting/breakout-ledger-synthetic.md`
