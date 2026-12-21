# A breakout backtest, bar by bar, with a gapped stop

| Field | Value |
|---|---|
| Demonstrates | Skills `backtest-design`, `execution-assumptions`, `event-driven-backtest`, `backtest-accounting-review`, `benchmark-selection`, `backtest-reporting` (0.1.0) |
| Data | **Synthetic.** 30 daily bars from a seeded random walk with an added overnight gap, rounded to 2 decimals. The seed was **chosen by search** so that one short series shows a signal exit, a gapped stop and an open position |
| Period and frequency | 30 daily bars |
| Key assumptions | Start 10,000; whole units; signals at the close, fills at the next open; resting stop inside the bar; slippage 5 bps per side; fee 1.00 per order; no interest on cash |
| How figures were produced | Python script from the rounded table; stop fill and final equity re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well. Because the series was selected, its result says
> nothing, good or bad, about breakout strategies.

## Scenario

"Backtest this breakout rule with a stop, and tell me whether it made money."

## 1. Plan (`backtest-design`)

| Item | Decision |
|---|---|
| Entry | Flat and C(t) > highest high of the previous 5 bars → buy at open t+1 |
| Signal exit | Long and C(t) < lowest low of the previous 3 bars → sell at open t+1 |
| Stop | Entry fill − 1.00, resting in the market from the fill onwards |
| Size | floor(1% × equity at the signal close ÷ 1.00) units, so the planned loss is about 1% |
| Feasibility | At most a few trades in 30 bars: **mechanics only, no conclusion possible** |
| Benchmarks, fixed in advance | Buy-and-hold from open 7 (the first possible fill); the same average exposure |

This is a shortened teaching rule, not the catalogue's
[Donchian breakout](../../strategies/breakout/donchian-breakout.md), which uses longer
channels and stops checked on closes.

## 2. Data (*Synthetic*)

| Bar | Open | High | Low | Close | Equity at close |
|---|---|---|---|---|---|
| 1 | 40.11 | 40.18 | 40.03 | 40.14 | 10,000.00 |
| 2 | 40.04 | 40.28 | 40.03 | 40.23 | 10,000.00 |
| 3 | 40.14 | 40.66 | 40.08 | 40.44 | 10,000.00 |
| 4 | 40.50 | 40.67 | 40.39 | 40.57 | 10,000.00 |
| 5 | 40.43 | 40.84 | 40.35 | 40.79 | 10,000.00 |
| 6 | 40.70 | 41.45 | 40.69 | 41.16 | 10,000.00 |
| 7 | 41.18 | 41.47 | 40.80 | 40.99 | 9,977.94 |
| 8 | 41.05 | 41.14 | 41.00 | 41.07 | 9,985.94 |
| 9 | 40.84 | 41.31 | 40.84 | 41.20 | 9,998.94 |
| 10 | 41.23 | 41.69 | 40.96 | 41.55 | 10,033.94 |
| 11 | 41.56 | 41.72 | 41.49 | 41.71 | 10,049.94 |
| 12 | 41.63 | 41.78 | 41.62 | 41.64 | 10,042.94 |
| 13 | 41.54 | 41.58 | 41.20 | 41.20 | 9,998.94 |
| 14 | 41.32 | 41.40 | 41.08 | 41.16 | 9,994.94 |
| 15 | 41.48 | 42.07 | 41.48 | 41.99 | 10,023.87 |
| 16 | 42.27 | 42.51 | 41.85 | 42.05 | 9,998.75 |
| 17 | 42.10 | 42.34 | 41.89 | 42.19 | 10,012.75 |
| 18 | 42.06 | 42.09 | 41.65 | 41.75 | 9,968.75 |
| 19 | 39.87 | 39.92 | 39.85 | 39.88 | 9,777.76 |
| 20 | 38.09 | 38.17 | 38.07 | 38.11 | 9,777.76 |
| 21 | 38.18 | 38.34 | 38.17 | 38.33 | 9,777.76 |
| 22 | 38.42 | 38.85 | 38.39 | 38.73 | 9,777.76 |
| 23 | 38.55 | 38.68 | 38.48 | 38.62 | 9,777.76 |
| 24 | 38.57 | 39.99 | 38.53 | 39.73 | 9,777.76 |
| 25 | 39.93 | 40.07 | 39.74 | 39.88 | 9,777.76 |
| 26 | 39.86 | 40.33 | 39.81 | 40.27 | 9,777.76 |
| 27 | 40.29 | 40.64 | 40.27 | 40.63 | 9,807.79 |
| 28 | 40.76 | 41.55 | 40.70 | 41.36 | 9,878.60 |
| 29 | 41.34 | 41.52 | 41.32 | 41.35 | 9,877.63 |
| 30 | 41.51 | 41.58 | 41.48 | 41.55 | 9,897.03 |

Equity is *Derived* by the simulation below.

## 3. Ledger (`event-driven-backtest`)

Order inside each bar: open fills → stop check → mark at close → signal.

| Bar | Event | Units | Price | Cash after | Detail |
|---|---|---|---|---|---|
| 6 | Signal: buy | 100 | — | 10,000.00 | close 41.16 > 40.84 |
| 7 | Buy at open | 100 | 41.2006 | 5,878.94 | stop 40.2006 |
| 14 | Signal: sell | 100 | — | 5,878.94 | close 41.16 < 41.20 |
| 15 | Sell at open | 100 | 41.4593 | 10,023.87 |  |
| 15 | Signal: buy | 100 | — | 10,023.87 | close 41.99 > 41.78 |
| 16 | Buy at open | 100 | 42.2911 | 5,793.75 | stop 41.2911 |
| 19 | Stop sell | 100 | 39.8501 | 9,777.76 | open 39.87, stop 41.2911 |
| 26 | Signal: buy | 97 | — | 9,777.76 | close 40.27 > 40.07 |
| 27 | Buy at open | 97 | 40.3101 | 5,866.68 | stop 39.3101 |

**The stop on bar 19.** The stop was 41.2911, but the bar **opened** at 39.87,
already below it. The fill is min(open, stop) = 39.87, less 5 bps = 39.8501. Loss: 100
× (39.8501 − 42.2911) − 2.00 = **−246.11**, against a planned loss of about 100.

## 4. Trades

| Trade | Entry | Exit | Units | Profit after costs | Exit type |
|---|---|---|---|---|---|
| 1 | bar 7 at 41.2006 | bar 15 at 41.4593 | 100 | 23.87 | Signal |
| 2 | bar 16 at 42.2911 | bar 19 at 39.8501 | 100 | −246.11 | Stop (gap) |
| 3 | bar 27 at 40.3101 | open, marked at 41.55 | 97 | 119.27 (unrealised) | — |

## 5. Reconciliation (`backtest-accounting-review`)

| Check | Result |
|---|---|
| Closed-trade profit | −222.24 |
| Open profit, after the entry fee | 119.27 |
| Sum | −102.97 |
| Final equity − 10,000 | 5866.68 + 97 × 41.55 − 10,000 = −102.97 ✓ |
| Cash never negative | ✓ (lowest 5793.75) |
| All fills before slippage inside their bar's range | ✓ |

## 6. What the fill rule decides (`execution-assumptions`)

| Version | Final equity | Return |
|---|---|---|
| **Base: gap fills at the open** | 9,897.03 | −1.03% |
| Error: stop always fills at the stop price | 10,041.55 | +0.42% |
| No slippage or fees | 9,912.22 | −0.88% |
| Three times slippage and fees | 9,866.64 | −1.33% |
| Entries and signal exits one bar later | 10,192.57 | +1.93% |

**The sign of the result depends on one fill assumption.** Assuming that a stop
always fills at its price turns a loss into a gain. No summary statistic would
show this; the ledger does.

The one-bar delay looks **better**. That is not a discovery: with three trades,
shifting the fills by a day moves the result by a few percent in either
direction by chance. Adopting the delay now would be choosing after seeing the
answer.

## 7. Report (`backtest-reporting`)

> **Historical-style simulation on synthetic data. Not live performance and not
> an expectation of future results.** The rule lost 1.03% over 30 bars after
> costs, with two closed trades and one open. The sample is far too small to
> judge the rule.

| Metric | Strategy | Buy-and-hold from open 7 |
|---|---|---|
| Total return, net | −1.03% | 0.84% |
| Maximum drawdown (closes) | −2.71% | −9.64% |
| Time with a position at the close | 15 of 30 bars | 24 of 30 bars |
| Average weight invested | 21% | about 100% from bar 7 |
| Same average exposure, approximate return | 0.17% | |
| Traded value ÷ starting equity | 2.0× | 1.0× |
| Total costs | 15.19 | 5.98 |
| Closed trades | 2 (1 win, 1 loss) | |

**Withheld on purpose:** CAGR, annualized volatility, Sharpe, Sortino, Calmar,
win rate, profit factor and expectancy. Thirty bars and two closed trades cannot
support them.

| Bias | Status |
|---|---|
| Look-ahead | Clean: channels exclude the current bar; fills follow signals |
| Execution timing | Clean: next open; stop uses the worse of open and stop |
| Selection | **Found:** the series was chosen by search to show these events |
| Survivorship, corporate actions, calendar | Not applicable to synthetic data |
| Data snooping | One rule, not tuned; five fill and cost versions shown |

## What to notice

- **"Risk 1%" was not a limit.** The gap made the loss about 2.5 times the
  planned one. A stop sets the trigger, not the price.
- **Reconcile first, interpret second.** The table in section 6 can be trusted
  only because section 5 adds up.
- **Leaving out metrics is part of good reporting.** A Sharpe ratio could be
  calculated here; it would mean nothing.
