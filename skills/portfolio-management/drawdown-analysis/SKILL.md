---
name: drawdown-analysis
description: Analyses a portfolio's drawdowns in depth - the full list of drawdown episodes with depth, start, trough and recovery dates, time under water, which holdings and factors contributed to each, how the current drawdown compares with history, and what drawdowns are plausible under stated volatility assumptions - using the standard drawdown definitions without re-deriving them. Use when a user asks "how bad have my losses been?", "what caused the last drawdown?", "is this drawdown normal?", "how long until recovery?" or "what drawdown should I expect at this volatility?". Not for headline maximum drawdown and ratios only (risk-adjusted-performance), a strategy that may be broken (strategy-regime-analysis, strategy-rejection) or stop-loss rules (position-sizing).
license: MIT
metadata:
  version: "0.1.1"
---

# Drawdown Analysis

Produces a **drawdown profile**: every episode above a stated depth, their
causes by holding or factor, the current position against history, and a
range of plausible drawdowns under stated assumptions. Maximum drawdown alone
is one observation; the profile shows how often, how deep and how long.

**Never broken:** a drawdown "expectation" is never a promise. Simulated or
formula-based drawdowns are labelled *Estimated* with their assumptions, and
history shows only what happened in one sample.

## When to use

- Understanding past losses of a portfolio or fund.
- "Is the current drawdown unusual?"
- Explaining what drove a drawdown.
- Setting drawdown-aware limits with `risk-limits`.

## When not to use

- Maximum drawdown and Calmar ratio only → `risk-adjusted-performance`,
  whose definitions this skill uses.
- Whether a strategy is broken → `strategy-regime-analysis`,
  `strategy-rejection`.
- Exit rules for one position → `position-sizing`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Portfolio value or return series, dated, with cash flows separated | Stop and ask; deposits and withdrawals distort drawdowns |
| Frequency | Ask |

### Optional

| Input | What it improves |
|---|---|
| Holdings history or holding returns | Contributors per episode |
| Factor returns | Factor contributors |
| Benchmark | Drawdown relative to benchmark |
| Volatility assumption | Plausible-drawdown range |

### Data requirements and alternatives

- Use returns after removing external cash flows (time-weighted); see
  `return-calculation`.
- **Code or spreadsheet:** running maximum and drawdown series with
  formulas; simulation with code.
- **No code:** monthly data over a few years can be done by hand; skip
  simulation and say so.
- Daily data finds deeper intra-month drawdowns than monthly; state the
  frequency.
- **No file access:** the user pastes dated values or returns.
- **No browsing:** not needed; returns come from the user.

## Workflow

1. **Build the wealth index** from time-weighted returns; record frequency.
2. **Compute the drawdown series:** wealth ÷ running maximum − 1.
3. **List episodes** deeper than a threshold (default 5%): peak date,
   trough date, depth, recovery date (or *Not recovered*), time to trough,
   time to recover.
4. **Attribute each major episode:** contribution of each holding (weight ×
   return over peak-to-trough) or factor.
5. **Place the current drawdown:** depth and length against the episode
   list.
6. **Estimate plausible drawdowns** under a stated volatility and return
   (Methods), labelled *Estimated*.
7. **Compare with the benchmark** over the same episodes, if supplied.
8. **Report** with sample-size caveats.

**Stop and ask the user when:** cash flows are mixed into values, or the
history is too short to contain any full drawdown and recovery.

## Methods and decision criteria

```text
Wealth W_t = Π (1 + r_s)  ;  Peak P_t = max(W_0..W_t)
Drawdown DD_t = W_t ÷ P_t − 1
Gain needed to recover = 1 ÷ (1 + DD) − 1      (−20% needs +25%; −50% needs +100%)
Contribution of holding i over an episode ≈ w_i(at peak) × r_i(peak to trough)   (approximate; ignores rebalancing)
```

Plausible-drawdown range: simulate many return paths of the same length with
the stated mean and volatility (and, if possible, block-resampled history to
keep fat tails and clustering); report the median and 90th percentile
maximum drawdown. Label *Estimated*; independent normal returns understate
deep drawdowns.

| Reading | Rule (default) | User can change? |
|---|---|---|
| Current drawdown unusual | Deeper or longer than all but one past episode | Yes |
| Concentrated cause | One holding or factor explains more than half the episode loss | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Few episodes: say how many; the worst past drawdown is not the worst
  possible.
- Smoothed or infrequently priced holdings hide drawdowns; flag them.
- Separate realised history (*Derived*) from simulated ranges (*Estimated*).

## Output

1. **Summary:** worst, typical and current drawdown.
2. **Episode table:** peak, trough, depth, recovery, durations.
3. **Contributors** to the main episodes.
4. **Current drawdown in context.**
5. **Plausible range** with assumptions.
6. **Benchmark comparison; limitations.**

## Limitations and failure conditions

- A short history has few episodes and understates tail risk.
- Contribution splits are approximate when weights changed during an
  episode.
- Future drawdowns depend on conditions not in the sample.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `risk-adjusted-performance`, `return-calculation`,
  `monte-carlo-robustness`, `bootstrap-confidence-intervals`, `risk-limits`
