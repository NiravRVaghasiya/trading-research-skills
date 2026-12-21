# Specification guide

| Field | Value |
|---|---|
| Scope | Block order for a strategy specification; how to replace vague wording; conflict cases to settle |
| Used by | `strategy-rule-specification` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Block order

1. **Identity:** name, ID, family, version, status (*Defined*), date.
2. **Hypothesis:** one or two sentences, and what would falsify it.
3. **Scope:** asset classes, bar frequency, holding period, universe rule.
4. **Required data:** fields, frequency, adjustment, history, publication lag.
5. **Signal rules:** entry long, entry short, exits, timing. No sizing here.
6. **Position sizing:** formula, units, which equity and price are used.
7. **Portfolio constraints:** positions, weights, gross and net, ranking rule
   when signals exceed capacity.
8. **Risk controls:** stops, loss limits, conditions that halt trading.
9. **Parameters:** name, meaning, default, research range, unit.
10. **Execution assumptions:** order type, time, fees, slippage, liquidity,
    rebalancing.
11. **Expected regimes, weaknesses, benchmarks.**
12. **Validation requirements.**
13. **Example:** one entry and one exit with numbers.

## Ambiguity table

| Vague wording | Questions it hides | Exact version (example) |
|---|---|---|
| "Buy the breakout" | Above what? Close or intraday? Does the level include today? | C(t) > highest high of bars t−20 … t−1; buy at open t+1 |
| "In an uptrend" | Which measure and timeframe? | C(t) > SMA(200, t), daily closes |
| "Oversold" | Which indicator, smoothing, level? | RSI(3, Wilder) < 15 at close t |
| "High volume" | Compared with what? | V(t) ≥ 2 × mean of V(t−20 … t−1) |
| "Near support" | Which level, how near, known when? | Within 0.5 × ATR(14, t) of a swing low confirmed by bar t |
| "Confirmed" | By what, and how many bars later? | Two consecutive closes above the level |
| "Cut losses quickly" | At what price, checked when, filled where? | C(t) < fill − 2 × ATR(20) of the signal bar; sell at open t+1 |
| "Let winners run" | What ends the trade? | Exit at C(t) < lowest low of bars t−10 … t−1 |
| "Risk 1%" | Of what equity? Loss or position value? | Units = floor(0.01 × equity at close t ÷ stop distance) |
| "Rebalance monthly" | Which day, which prices, to what tolerance? | Decide at the last close of the month, trade at the next open if off target by more than 1 point |
| "Top stocks" | Of which list, as known when? | Top 20% of point-in-time index members |

## Conflicts to settle in writing

| Case | Reasonable default |
|---|---|
| Entry and exit signals on the same bar | Exit wins; no entry |
| Signal while already in the position | Ignore; no adding |
| Stop and target both inside one bar's range | Assume the stop came first, unless finer data shows otherwise |
| Gap through the stop | Fill at the open, not at the stop price |
| More signals than slots | State a ranking known at decision time |
| First bar: condition already true | No entry for event rules; entry for state rules |
| Missing bar or halt | No new entry; exits at the next available open, flagged |
| Position open at the end of data | Value at the last close; report as open, not as a completed trade |
| Rounding | Round units down; leave the rest in cash |

## Counting free parameters

Count every number, filter or choice that was, or could have been, tuned:
lengths, thresholds, stop multiples, filters switched on or off, the universe
and the rebalance day. *Synthetic* example: a crossover with two lengths, a
stop multiple, an ADX filter and its level has five, even if only the two
lengths appear in the description.

## Common mistakes

- Giving sizing in the entry rule, so a change of risk alters the trade list.
- Describing an exit only for winning trades.
- Writing "at the close" without saying whether the signal uses that close.
