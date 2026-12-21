---
name: monte-carlo-robustness
description: Runs or interprets Monte Carlo analysis of a backtest's trade sequence - reshuffling trade order, resampling trades with replacement, randomly skipping trades - to show the range of drawdowns, losing streaks and end results that the same trades could have produced, and whether the reported drawdown was lucky. Use when a user asks "what drawdown should I plan for?", "was my equity curve lucky?", "run a Monte Carlo on my trades" or wants a risk-of-ruin estimate. Not for testing whether an edge exists (permutation-testing), intervals for a Sharpe ratio or mean (bootstrap-confidence-intervals) or scenario shocks to a portfolio.
license: MIT
metadata:
  version: "0.1.1"
---

# Monte Carlo Robustness

Produces a **distribution of paths** from one trade list. A backtest shows a
single order of wins and losses; another order with the same trades would have
felt very different. The main use is planning for drawdown.

**Never broken:** Monte Carlo on trades is not evidence of an edge. It assumes
that the trades are representative, then rearranges them. If the backtest was
overfitted, every simulated path is too.

## When to use

- Setting a drawdown expectation or a stop-trading level before paper trading.
- Judging whether a reported maximum drawdown was flattering.
- Estimating the chance of reaching a stated loss at a given trade size.

## When not to use

- "Is there any real effect?" → `permutation-testing`.
- "How precise is this Sharpe ratio or mean?" →
  `bootstrap-confidence-intervals`.
- Fills, costs or timing are unverified → `backtest-audit` first.

## Inputs

### Required

| Input | If missing |
|---|---|
| Closed trades in time order, each as a **return on equity at entry** | Ask; profit in currency works only for fixed-size trading, with sums instead of products |
| Entry and exit dates | Ask; without them overlap cannot be checked and the result is marked *overlap unknown* |

### Optional

| Input | What it improves |
|---|---|
| Daily or monthly returns | Needed when trades overlap |
| Loss level that matters to the user | Probability of reaching it |
| Trades per year | Converts trade counts into a horizon |

### Data requirements and alternatives

- At least about 30 closed trades; 100 or more for tail figures.
- **Can run code:** 10,000 paths, with the random seed recorded.
- **Spreadsheet** (40 trades in A2:A41): put `=RAND()` in D2:D41 and read a
  shuffled order with `=INDEX(A$2:A$41,RANK.EQ(D2,D$2:D$41))`; for resampling
  use `=INDEX(A$2:A$41,RANDBETWEEN(1,40))`. Build 200 or more columns.
- **Neither:** compute the actual drawdown and the worst possible order (all
  losses in a row) by hand. Mark the distribution *not run*.
- **No file access:** the user pastes the trade returns.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Check units.** Are returns on equity, on position or in currency? Convert
   to returns on equity, or stop.
2. **Check overlap.** If trades are open at the same time, or cluster on the
   same dates, do not shuffle trades: use blocks of daily or monthly portfolio
   returns.
3. **Record the actual path:** end result, maximum drawdown, longest losing
   streak.
4. **Choose the question,** then the method (Methods).
5. **Run** and record paths, seed and method.
6. **Check order effects.** If the actual losing streak or drawdown is worse
   than in 95% of shuffles, losses cluster and shuffling hides risk. Rerun with
   blocks of consecutive trades.
7. **Place the actual drawdown** in the distribution.
8. **Report the planning figure** from the bad tail, never the median alone.
9. **Repeat once with a weaker edge:** subtract half the average trade from
   every trade, since a real edge is usually smaller than the tested one.

**Stop and ask the user when:** fewer than 30 trades exist, units are unclear,
or the user wants to raise trade size because the median path looks good.

## Methods and decision criteria

| Method | Keeps | Changes | Answers |
|---|---|---|---|
| Shuffle order (no replacement) | Exactly these trades; the compounded end result | Drawdown, streaks | Was the order lucky? |
| Resample (with replacement) | Average behaviour | End result and drawdown | What range could a similar run give? |
| Random skip (drop 10%, changeable) | Order | Which trades happen | Does it hinge on a few trades? |
| Block shuffle or resample | Short-run clustering | Order of blocks | Same questions when results are dependent |

```text
Equity path    W(k) = Π (1 + r(i)), i = 1..k         W(0) = 1
Drawdown(k)    = W(k) / max(W(0..k)) − 1
Worst order    = Π (1 + r(i)) over losing trades only, − 1
Simulation error of a share p from B paths ≈ √(p(1 − p) / B)
```

With B = 10,000 a 5% share has an error of ±0.2 points; with 1,000, ±0.7.

*Synthetic example,* ten trades in % of equity: +4, −2, −3, +6, −1, −4, +5, −2, +3,
−3. End result +2.4%, maximum drawdown −5.0%. From 20,000 paths, worst 5% on
the left:

| | 5th percentile | Median | 95th percentile |
|---|---|---|---|
| Drawdown, shuffled | −12.4% | −8.0% | −5.0% |
| Drawdown, resampled | −17.5% | −8.7% | −4.0% |
| End result, resampled | −14.4% | +2.4% | +23.6% |

About 95% of orders gave a deeper drawdown than the reported one: the order was
lucky. The worst order gives −14.1%. Ten trades show the arithmetic only; they
could not support a plan.

| Finding | Reading (default) |
|---|---|
| Actual drawdown milder than 90% of shuffles | Flattering order; plan with the 5th percentile |
| Anything between | Ordinary order; still plan with the 5th percentile |
| Actual drawdown deeper than 95% of shuffles | Losses cluster: shuffling understates risk, use blocks |
| End result turns negative in over 20% of random-skip paths | Rests on few trades |

**Risk of ruin** = share of resampled paths that touch the user's stated loss
level within the stated number of trades. Always give level, horizon and trade
size with it.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*. Simulated paths are *Derived* from a backtest.
- Never present "share of paths that end positive" as the probability of making
  money. The average of the sample is carried into every path.
- Resampling cannot produce a single loss larger than the largest in the list.
  Add a stated gap or crash loss as a separate case.
- Closed trades hide losses inside trades: drawdown is understated when
  positions are held for long.
- State *completed* or *suggested, not run* for each method.

## Output

1. **Planning drawdown** with method, horizon and trade size.
2. **Actual path:** end result, drawdown, longest losing streak, and its
   position in the distribution.
3. **Distribution table:** 5th, 50th and 95th percentiles per method.
4. **Weaker-edge case.**
5. **Risk of reaching the stated loss,** if asked.
6. **Set-up:** paths, seed, block length, units, overlap check.
7. **Not run and limitations.**

## Limitations and failure conditions

- Simulated futures contain only past trades; a new kind of market is not in
  the list.
- Independence is assumed unless blocks are used.
- If position size depends on recent results or volatility, trades depend on
  their order: the rules must be rerun, not the trades shuffled.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `bootstrap-confidence-intervals`, `permutation-testing`,
  `risk-adjusted-performance`, `strategy-robustness-assessment`
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
