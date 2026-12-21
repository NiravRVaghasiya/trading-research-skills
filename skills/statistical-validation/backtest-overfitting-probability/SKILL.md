---
name: backtest-overfitting-probability
description: Estimates the Probability of Backtest Overfitting (PBO) with combinatorially symmetric cross-validation (CSCV) - how often the variant that looked best in one half of history falls to the lower half of the ranking in the other - checks that the method is defensible for the data, and explains what the number cannot show. Use when a user has return series for all strategy variants or parameter settings tried and asks "how overfitted is my selection?", "what is the PBO?" or wants CSCV. Not for one strategy without variants, correcting a p-value for trial count (multiple-testing-adjustment) or tests that respect time order (walk-forward-validation).
license: MIT
metadata:
  version: "0.1.2"
---

# Backtest Overfitting Probability

Produces an estimate of how often **picking the best backtest** would have
picked a below-average performer on unseen data. It tests the act of choosing,
not the chosen strategy.

**Never broken:** it needs the returns of **every** variant tried. Computed on a
selection of good ones, the number is meaningless and is not reported.

## When to use

- A grid or family of variants was run and the best one was kept.
- The user asks whether optimisation found something or fitted noise.
- As one row of a `backtest-audit`.

## When not to use

- Only the winner's returns survive → `multiple-testing-adjustment`.
- One rule without variants → `out-of-sample-validation`.
- Choosing a setting → `parameter-research`. This test must not be used to
  select.

## Inputs

### Required

| Input | If missing |
|---|---|
| Table of net returns: one row per period, one column per variant, same dates | Stop; deliver the plan marked *suggested, not run* |
| Confirmation that no tried variant was left out | Ask; if some are missing, do not report a PBO |
| The measure used for choosing (default: Sharpe ratio) | Use the one the user actually used |

### Optional

| Input | What it improves |
|---|---|
| Longest holding period and lookback | Block length, leakage check |
| Average correlation between variants | Interpretation |

### Data requirements and alternatives

- At least about 8 variants, and blocks long enough to rank variants (30 or more
  periods in each half at the very least; several years is better).
- **Can run code:** all steps. **Spreadsheet:** feasible with 4 to 6 blocks
  (6 to 20 combinations). **Neither:** interpret a supplied result only.
- **No file access:** the user pastes block-by-block results per variant.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Check that the method is defensible** (Methods). If not, name the failed
   condition and stop.
2. **Align** all variants on the same dates, including periods in cash.
3. **Choose the number of blocks S** (even) and cut the history into S equal
   consecutive blocks.
4. **Run the splits.** For each way of choosing half the blocks: find the best
   variant there, then its rank in the other half. Full steps and a worked
   table are in `references/cscv-procedure.md`.
5. **PBO** = share of splits in which that rank is in the lower half.
6. **Compute the companions:** share of splits with an unseen loss, and the
   average measure in the chosen half against the unseen half.
7. **Repeat with another S** and report both.
8. **Check for look-alikes:** if variants are nearly the same or equally good,
   ranks are noise and a high PBO says nothing bad (Methods).
9. **Interpret,** with the uncertainty of the estimate itself.

**Stop and ask the user when:** variants have different dates, some were
deleted, or the user wants to pick a new variant from these results.

## Methods and decision criteria

**Defensible only if all hold**

| Condition | Why |
|---|---|
| All variants tried are included | Otherwise the search is understated |
| Same dates, same costs, net returns | Ranks must be comparable |
| Blocks much longer than holding period and lookback | Otherwise neighbouring blocks share trades |
| The choice was made by a rule (highest Sharpe) | The method repeats that rule |
| No look-ahead in the variants | Leaked information persists in every block |

| Choice | Default | User can change? |
|---|---|---|
| Blocks S | 10, or 6 when there are under about 100 periods | Yes |
| Measure | The one used for choosing | Yes |

**How uncertain is a PBO?** *Synthetic* check with variants that had **no skill
at all:**

| Variants, periods, blocks | Average PBO | Middle 90% of results | Share at 0.20 or lower |
|---|---|---|---|
| 8, 60, 6 (300 simulations) | 0.48 | 0.10 to 0.90 | 19% |
| 50, 240, 8 (60 simulations) | 0.49 | 0.20 to 0.76 | 7% |

So a low PBO from a short history is weak reassurance: useless strategies
produced one in about a fifth of the small cases.

**High does not always mean bad.** In the same small set-up, eight variants that
were all **equally good** (true Sharpe ratio 1.5) gave an average PBO of 0.51,
because choosing among equals is a coin toss. Read PBO with the unseen loss
share.

| PBO | Unseen loss share | Reading (default) |
|---|---|---|
| 0.5 or more | High | Choosing the best added nothing, and it loses: strong warning |
| 0.5 or more | Low | Variants are about equal: use the family's average as the estimate, not the winner |
| 0.2 to 0.5 | Any | Choosing helps little or uncertainly |
| Under 0.2 | Low | Ranking persisted in this history; weak support if the history is short |
| Under 0.2 | High | The least bad variant is consistent; still a losing family |

These limits are conventions of this skill, not statistical thresholds.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Splits overlap heavily. Do not compute an error from their number as if they
  were independent.
- Time order is ignored: later data is used to choose and earlier data to
  judge. It is a test of selection, not a simulation of trading.
- Variants that share a bias (survivorship, missing costs) share it in every
  block; PBO cannot see it.
- Never describe PBO as "the probability that the strategy fails".

## Output

1. **Statement:** PBO, number of variants, blocks and splits, reading.
2. **Defensibility checklist** with each condition met or not.
3. **Companions:** unseen loss share; average measure chosen against unseen.
4. **Second S** for comparison.
5. **Which variant was chosen how often.**
6. **Average correlation** and the look-alike check.
7. **Not run and limitations.**

## Limitations and failure conditions

- Says nothing about trials that are not in the table.
- With few variants, ranks are coarse and the estimate jumps.
- A whole family fitted to one history can look stable inside that history.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `multiple-testing-adjustment`, `walk-forward-validation`,
  `parameter-research`, `parameter-sensitivity`
- Worked example: `examples/statistical-validation/best-of-eight-synthetic.md`
