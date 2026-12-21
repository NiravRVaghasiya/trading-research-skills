---
name: benchmark-selection
description: Chooses fair benchmarks for a trading strategy or backtest before results are seen - market index, equal exposure, risk-matched, naive-rule and random-entry comparisons - checks that each is investable, uses the same currency, dividends, costs and dates, and explains what beating it would show. Use when a user asks "what should I compare this to?", "is the S&P 500 the right benchmark?" or presents returns without a reference. Not for computing alpha, beta or information ratio (correlation-beta-analysis, risk-adjusted-performance) or comparing rival strategies (strategy-comparison).
license: MIT
metadata:
  version: "0.1.0"
---

# Benchmark Selection

Produces a **benchmark set with reasons**: usually two or three references,
each answering a different question. "Did it make money?" needs cash. "Did it
beat doing nothing clever?" needs the market. "Did the rule add anything?"
needs the same exposure without the rule.

**Never broken:** benchmarks are fixed before results are seen. One added later
is labelled as such.

## When to use

- Planning a backtest or a performance report.
- A return is quoted with no reference, or a strange one.
- A long/flat strategy is praised for a lower drawdown.

## When not to use

- The benchmark is fixed and ratios are needed →
  `risk-adjusted-performance`.
- Two candidate strategies → `strategy-comparison`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Strategy type, universe, currency, long/short, average exposure | Ask; exposure may be estimated from the rules |
| Period and frequency | Ask |

### Optional

| Input | What it improves |
|---|---|
| Strategy returns and exposure series | Equal-exposure and risk-matched versions |
| The user's real alternative | Most relevant comparison of all |

### Data requirements and alternatives

- Choosing needs no data. Computing needs total-return benchmark prices over
  the same dates; if unavailable, name the benchmark and mark its result
  *Unavailable*.
- **No code:** equal-exposure return ≈ exposure × market return + (1 −
  exposure) × cash return, as a first estimate.
- **No file access:** the user pastes returns. **No browsing:** index data is
  *User-provided*.

## Workflow

1. **Describe the strategy's passive part:** what would the same money do
   without the rule?
2. **Pick one benchmark per question** (Methods), three at most.
3. **Test each** against the fairness checklist.
4. **Align:** same start (the first date the strategy **could** have traded),
   end, frequency, currency, dividends, cash return.
5. **Apply costs** where the benchmark would have them.
6. **Write in advance** what beating or missing each would mean.
7. **Record** the choice with its date.

**Stop and ask the user when:** no investable benchmark exists in the
strategy's currency or asset class, or the user wants to replace a benchmark
after seeing results.

## Methods and decision criteria

| Question | Benchmark | Suits |
|---|---|---|
| Better than holding the asset? | Buy-and-hold, total return | Long-only, single instrument |
| Better than simply owning less? | Constant mix at the strategy's average exposure, rest in cash | Any strategy that is sometimes in cash |
| Better at the same risk? | Market scaled to the strategy's volatility | Different risk levels |
| Does selection add anything? | Equal-weighted eligible universe, same dates and costs | Stock picking, factors |
| Does timing add anything? | Same trades with random entry dates (many runs) | Event and entry signals |
| Better than a simple rule? | One plain rule, such as 12-month momentum or a 200-day average | Complex models |
| Better than no risk? | Cash, same currency | Market neutral, absolute return |

| Strategy | Default set |
|---|---|
| Long/flat timing | Buy-and-hold; constant mix at average exposure |
| Stock selection | Equal-weighted universe; market index |
| Long/short, beta near zero | Cash; a regression against the market to confirm the neutrality |
| Futures trend | Cash; the same futures held long with equal volatility scaling |
| Intraday | Cash; random direction at the same times |

**Fairness checklist:** investable; same asset class, region and currency;
total return if the strategy receives dividends; chosen in advance; rules
known; no survivorship (historical membership); same dates.

**Average exposure** = mean of daily gross or net weight, zero days included.
It comes from the full test, so this benchmark is for attribution after the
test, not a strategy someone could have chosen at the time. Say so.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Price index against a total-return strategy flatters the strategy by the
  dividend yield each year.
- Selection bias: show results against **all** benchmarks chosen, including
  the unfavourable ones.
- A benchmark with more or less risk needs a risk-matched view beside it.
- Never use a benchmark that began, or was popularised, because it did well.

## Output

1. **Benchmark table:** name, question answered, data source, total return
   (yes or no), costs, currency.
2. **Fairness checklist** per benchmark.
3. **Alignment rules.**
4. **Meaning of each outcome,** written before the test.
5. **Rejected benchmarks** and why.
6. **Limitations,** including unavailable data.

## Limitations and failure conditions

- No benchmark is neutral; each embeds its own bets.
- Over short periods, beating any benchmark is weak evidence.
- Suitability for the user's own goals cannot be judged from a strategy
  alone.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `risk-adjusted-performance`, `correlation-beta-analysis`,
  `strategy-comparison`, `backtest-design`
