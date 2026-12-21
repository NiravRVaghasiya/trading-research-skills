---
name: paper-trading-performance
description: Summarises and attributes a set of paper trades - trade count, win rate, average win and loss in R, expectancy with its standard error, profit factor, paper equity drawdown, then attribution of total P&L to the planned move, entry and exit slippage, gaps past stops, costs and rule deviations, by setup and strategy version - and compares the result with the backtest's expectation, with small-sample warnings throughout. Use when a user asks "how are my paper trades doing?", "what's my expectancy?", "is paper trading matching the backtest?", "where did my paper P&L come from?" or "performance attribution of my trades". Not for portfolio-versus-benchmark attribution (performance-attribution), one trade (trade-review) or live track records (outside this bundle).
license: MIT
metadata:
  version: "0.1.0"
---

# Paper Trading Performance and Attribution

Produces a **paper trading summary**: what a set of hypothetical trades
returned, where that result came from, and whether it is consistent with the
backtest that motivated it. Attribution here is trade-level: it splits P&L
into the move the plan captured, the cost of executing it, and the cost of
breaking the rules.

**Never broken:** paper results are hypothetical. They are never called a
track record or performance, never combined with live trades, and never
presented as evidence of future returns. Fewer than 30 trades are described,
not judged.

## When to use

- Periodic summaries of a paper-trading journal.
- Deciding whether forward results look like the backtest.
- Finding whether losses come from the method or from its execution.

## When not to use

- Portfolio return against a benchmark → `performance-attribution`.
- A single trade → `trade-review`.
- Risk-adjusted metrics for a return series → `risk-adjusted-performance`.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| Closed paper trades with planned levels, fills, costs, R and compliance status | Every figure comes from them | Ask for the journal; trades without plans are reported apart |
| Period and the list of strategy versions | Groups results | Ask |

### Optional

| Input | What it improves |
|---|---|
| Backtest results for the same version (win rate, expectancy in R, trade count, trial count) | Consistency check |
| Open paper trades | Marked separately as unrealised |
| Instrument returns over each holding period | Market-move comparison |

### Data requirements and alternatives

- **No file access:** the user pastes the summary table from the journal.
- **No code execution:** totals and averages fit a spreadsheet; standard
  error uses STDEV.S and SQRT.
- **No browsing:** not needed.

## Workflow

1. **Assemble the trade set.** Closed paper trades only; list open ones
   separately. Exclude no losing or abandoned trade. Group by strategy
   version: results from different major versions are not pooled.
2. **Summary statistics** (Methods) for each version and in total.
3. **Uncertainty.** Standard error of expectancy = standard deviation of R ÷
   √n; show expectancy ± 2 standard errors. Say plainly when the range
   includes zero.
4. **Attribution** of each trade's P&L, then summed:
   planned-price P&L (exit at the planned level minus planned entry) + entry
   slippage + exit slippage + gap beyond the stop + costs + deviation effect
   (actual minus plan-only outcome). The parts must sum to the realised P&L;
   show any residual.
5. **Compliance split:** statistics for rule-compliant and deviated trades
   separately.
6. **Against the backtest.** Is paper expectancy inside the range the
   backtest implies for this many trades? Is the paper win rate or average
   loss different? Remember the backtest's trial count: a selected backtest
   overstates what to expect.
7. **Drawdown** of cumulative paper P&L in money and R, with its length.

**Stop and ask the user when:** trades from different major versions are
mixed with no version recorded; or fills cannot be traced to a fill
convention.

## Methods and decision criteria

| Quantity | Formula |
|---|---|
| Win rate | Trades with P&L > 0 ÷ all closed trades |
| Average win, average loss | Mean R of winners; mean R of losers |
| Expectancy (R) | Mean R over all closed trades |
| Profit factor | Sum of winning P&L ÷ abs(sum of losing P&L); undefined with no losers |
| Standard error of expectancy | STDEV.S(R) ÷ SQRT(n) |
| Drawdown | Largest fall of cumulative P&L from a previous peak |

| Trades (n) | What may be said |
|---|---|
| Under 30 | Descriptive only: "so far"; no claim that the method works or fails, unless the plan's pass or fail criteria say otherwise |
| 30-99 | Compare with the backtest; wide uncertainty stated |
| 100 or more | Stronger comparison; regime and version changes still matter |

These thresholds are illustrative defaults; the user can change them, and
`strategy-hypothesis` criteria written in advance take priority.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Survivorship in the journal:** check for trade IDs that are missing from
  the sequence; ask about them.
- Paper fills are optimistic (no queue, impact or rejection); say that real
  results would likely be worse by an unknown amount.
- Do not choose a "best" setup from many and report its statistics without
  the number of setups compared (`multiple-testing-adjustment`).
- Never extrapolate paper P&L to an annual return.

## Output

**Paper trading summary** (PAPER - hypothetical results)

1. **Summary:** period, versions, n, expectancy ± 2 standard errors, the
   largest attribution item, sample-size statement.
2. **Statistics table** by version: n, win rate, average win and loss,
   expectancy, profit factor, drawdown.
3. **Attribution table:** planned move, entry slippage, exit slippage, gaps,
   costs, deviations, residual, total.
4. **Compliance split.**
5. **Comparison with the backtest,** with its trial count.
6. **Open trades** (unrealised), apart.
7. **Limitations and what more data would show.**

## Limitations and failure conditions

- Small samples dominate paper trading; most summaries can only describe.
- Paper attribution cannot measure market impact or missed fills.
- If plans were changed after entry without deviation entries, attribution
  is wrong; say so when the journal shows signs of it.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `trade-journaling`, `trade-review`, `risk-adjusted-performance`,
  `bootstrap-confidence-intervals`, `multiple-testing-adjustment`,
  `performance-attribution`
