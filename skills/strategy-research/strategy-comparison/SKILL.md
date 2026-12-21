---
name: strategy-comparison
description: Compares two or more trading strategies, or a strategy and its benchmark, on equal terms - same period, data, costs, exposure and measures - and tests whether the difference is larger than chance, how similar the strategies really are, and what each adds to the other. Use when a user asks "which strategy is better?", "is version 2 an improvement?", "how does this compare with buy and hold?" or shares several backtest results. Not for computing one stream's ratios (risk-adjusted-performance), choosing parameter values (parameter-research) or allocating capital between strategies (portfolio skills).
license: MIT
metadata:
  version: "0.1.2"
---

# Strategy Comparison

Produces a **like-for-like comparison** that says which differences are
established, which are within noise, and which come from unequal test
conditions. Most claims that one strategy beats another rest on different
periods, costs or amounts of risk.

**Never broken:** no strategy is called better on a difference smaller than
its uncertainty, and unequal conditions are fixed or disclosed before any
ranking.

## When to use

- Choosing which candidate to research further.
- Deciding whether a rule change improved a strategy.
- Strategy against benchmark.

## When not to use

- Only one return stream → `risk-adjusted-performance`.
- Cells of one optimisation grid → `parameter-research`.
- "Which should I invest in?" → give the analysis, not a recommendation.

## Inputs

### Required

| Input | If missing |
|---|---|
| Return series per strategy with dates (preferred), or summary results | With summaries only, compare descriptively and state that significance cannot be tested |
| Test conditions: period, universe, costs, fill rule, source (live, paper, simulated) | Ask; mark unknown conditions and lower confidence |

### Optional

| Input | What it improves |
|---|---|
| Benchmark and risk-free series | Fair reference |
| Trade lists | Turnover, overlap and dependence on a few trades |
| Number of variants behind each strategy | Discount for selection |

### Data requirements and alternatives

- Aligned dates at one frequency; 36+ months or 250+ days for any test.
- **Code or spreadsheet:** difference series, `=STDEV.S`, `=CORREL`.
- **Neither:** compare conditions and supplied summaries only.
- **No file access:** the user pastes returns or summary tables.
- **No browsing:** not needed; the skill uses only the user's results and
  data.

## Workflow

1. **Build the conditions table** (Methods) and mark each mismatch.
2. **Equalise:** cut to the common period, apply one cost model, one fill
   rule and one currency. What cannot be equalised is disclosed.
3. **Match risk:** compare as delivered, and again scaled to equal
   volatility. State any leverage this implies.
4. **Compute the same measures** for each: return, volatility, Sharpe,
   maximum drawdown, turnover, exposure, trade count.
5. **Test the difference** on the paired series (Methods).
6. **Measure similarity:** correlation of returns and overlap of positions.
7. **Check where the difference arises:** by year, and without the best and
   worst month. One episode is not general superiority.
8. **Adjust for selection:** a strategy chosen from 50 variants deserves more
   doubt than one specified once.
9. **Conclude** per question, not with one overall score.

**Stop and ask the user when:** periods do not overlap, or one result is live
and the other simulated and the user wants a single ranking.

## Methods and decision criteria

**Conditions to match:** period; universe and survivorship; price adjustment;
signal-to-fill delay; fees, slippage, borrow and financing; cash return;
currency; leverage; frequency; live, paper or simulated; variants tried.

**Paired test.** For strategies A and B on the same dates:

```text
d(t) = R_A(t) − R_B(t)                 after matching volatility, if risk differs
t = mean(d) / (stdev(d) / √n)          assumes little autocorrelation in d
```

**Rough size of noise in Sharpe differences.** With correlation ρ between two
strategies and y years of data, the standard error of the annualized
difference is about √(2(1 − ρ) / y) for modest Sharpe ratios. With y = 5: 0.63
at ρ = 0, 0.45 at ρ = 0.5, 0.28 at ρ = 0.8. A difference of 0.3 over five years
is within noise in the first two cases, and only about one standard error in
the third.

| Evidence | Wording to use |
|---|---|
| \|t\| ≥ 2, stable by sub-period, conditions matched | "A outperformed B in this sample under these conditions" |
| \|t\| < 2 | "No reliable difference found" |
| Conditions unmatched | "Not comparable on return; differences listed" |
| Correlation > 0.9 | "Nearly the same strategy"; prefer the simpler or cheaper |

When performance is similar, prefer fewer parameters, lower turnover, higher
capacity and a clearer mechanism. Say that this is a judgement.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Selection bias: state how each candidate was chosen and from how many.
- Survivorship: a list of strategies that "worked" omits those dropped.
- Benchmarks are chosen before viewing results and match the asset class.
- Never average unlike measures into one score without showing them.

## Output

1. **Answer** in two sentences, using the wording table.
2. **Conditions table** with mismatches and treatment.
3. **Results table,** as delivered and at equal volatility, labelled live,
   paper or simulated.
4. **Difference test:** mean, interval, t, n, correlation.
5. **Source of the difference** by period.
6. **Trade-offs** that numbers do not settle.
7. **Not checked and limitations.**

## Limitations and failure conditions

- Scaling to equal volatility assumes leverage is available and financed at a
  stated cost.
- Fat tails and volatility clustering make simple t-tests optimistic.
- A past ranking says little about the future ranking.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `risk-adjusted-performance`, `return-calculation`,
  `correlation-beta-analysis`, `parameter-research`,
  `strategy-robustness-assessment`
