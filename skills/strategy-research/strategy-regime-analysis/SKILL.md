---
name: strategy-regime-analysis
description: Tests how a trading strategy or signal behaves in different market conditions - trending or ranging, calm or volatile, rising or falling, easy or tight rates - using regime definitions that were knowable at the time, and judges whether a regime filter is justified or just another overfitted rule. Use when a user asks "when does this strategy work?", "why did it stop working?", "should I turn it off in high volatility?" or wants results split by market regime. Not for describing today's macro or market regime in general (market-regime-analysis) or formal out-of-sample validation (out-of-sample-validation).
license: MIT
metadata:
  version: "0.1.3"
---

# Strategy Regime Analysis

Produces a **regime profile** of a strategy: performance by market condition,
whether the differences match its mechanism, and how exposed it is to
conditions missing from the sample. It explains results; it rarely justifies a
switch.

**Never broken:** a regime label used for any trading rule must have been
knowable at the decision time. Labels assigned with hindsight are for
description only and are marked as such.

## When to use

- "When does this strategy make and lose money?"
- "It has lost for a year. Is it broken or is this normal?"
- Evaluating a proposed filter.

## When not to use

- What regime are we in now? → `market-regime-analysis`, or `trend-analysis` and
  `volatility-analysis` for one instrument.
- The strategy has no defined rules yet → `strategy-rule-specification`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy returns or trades with dates | Stop and ask |
| A market series to define regimes (usually the traded market) | Ask; else use the instrument itself |

### Optional

| Input | What it improves |
|---|---|
| Hypothesis and expected regimes written beforehand | Separates confirmation from storytelling |
| Macro series with release dates | Rate or growth regimes without look-ahead |

### Data requirements and alternatives

- Each regime needs several **separate episodes**, not only many days. One
  long bear market is one observation of a bear market.
- **Code or spreadsheet:** label dates, then `=AVERAGEIFS` by label.
- **Neither:** hand-label by calendar year from user-supplied annual results.
- **No file access:** the user pastes dated returns.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Write the expectation first:** from the mechanism, where should the
   strategy do well and badly?
2. **Choose at most two dimensions** from `references/regime-definitions.md`,
   with default thresholds. More dimensions create empty cells.
3. **Label each period** with data known **before** it begins (lag the label
   by one bar). Record days and number of episodes per label.
4. **Split the results:** mean return, volatility, hit rate, worst loss and
   share of total profit per regime, against the benchmark in the same
   regime.
5. **Test the differences** with episode counts in mind. Fewer than five
   episodes: descriptive only.
6. **Compare with the expectation** from step 1: confirmed, contradicted or
   not assessable.
7. **Check persistence:** how often does a label survive to the next period?
   A filter needs labels that last longer than the strategy's holding time.
8. **If a filter is proposed,** apply the filter test (Methods).
9. **Identify missing regimes:** conditions not present in the sample.

**Stop and ask the user when:** regimes were chosen after looking at the
strategy's losses, or the user wants to delete a bad period from the record.

## Methods and decision criteria

**Filter test: all must hold before a filter is added**

| Question | Needed |
|---|---|
| Was it predicted by the mechanism in advance? | Yes |
| Is the label available in real time, without revision? | Yes |
| Does it help in most episodes, not one? | Yes, with at least five episodes |
| Does it survive nearby thresholds (±20%)? | Yes |
| Is the gain larger than the cost of extra trades and lower exposure? | Yes |
| Does it hold on data not used to design it? | Yes; otherwise *Exploratory* |

**"Is it broken?"** Compare the current loss with the strategy's own history:

| Observation | Reading |
|---|---|
| Within past drawdown depth and length, in a regime expected to be poor | Consistent with normal behaviour; not proof of health |
| Worse than any earlier loss, or losses in a regime that should suit it | Evidence against the hypothesis: review for rejection |
| A mechanism has visibly changed (rules, costs, market structure) | Treat as a new, unvalidated situation |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Look-ahead: no full-sample percentiles, smoothed state probabilities that
  use later data, or official recession dates announced months afterwards.
- Data snooping: count every regime definition tried, including those that
  showed nothing.
- Show **all** regimes; never only the favourable one.
- Removing bad regimes after the fact is not a performance estimate.

## Output

1. **Answer:** where it earned and lost, with confidence.
2. **Expectation written beforehand** (or "none was recorded").
3. **Regime definitions** with thresholds and timing.
4. **Regime table:** days, episodes, return, volatility, hit rate, worst
   loss, share of profit, benchmark.
5. **Expectation against evidence.**
6. **Filter verdict,** if asked: justified, exploratory or not justified.
7. **Missing regimes, trial count, limitations.**

## Limitations and failure conditions

- Regimes are simplifications: boundaries are arbitrary and transitions are
  where losses often occur.
- Few episodes mean low confidence however many days there are.
- A profile of the past does not tell which regime comes next.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-regime-analysis`, `trend-analysis`, `volatility-analysis`,
  `strategy-robustness-assessment`, `strategy-rejection`
