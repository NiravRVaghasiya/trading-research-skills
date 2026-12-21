---
name: risk-adjusted-performance
description: Computes and interprets drawdowns (maximum drawdown, duration, recovery) and risk-adjusted performance ratios - Sharpe, Sortino, Calmar, information ratio and tracking error - with stated risk-free rate, target return, benchmark, frequency and annualization, plus the statistical uncertainty of each ratio and the effect of small samples and autocorrelation. Use when a user asks for a Sharpe ratio, Sortino, Calmar, max drawdown, information ratio, tracking error, or to compare the risk-adjusted performance of strategies, funds or portfolios. Not for raw return calculation (return-calculation), VaR (var-cvar-estimation) or deciding whether a backtest is overfitted (multiple-testing-adjustment, backtest-overfitting-probability).
license: MIT
metadata:
  version: "0.2.1"
---

# Risk-Adjusted Performance

Produces **drawdown statistics and risk-adjusted ratios with their
conventions and uncertainty**. These ratios are the most quoted and most
misused numbers in performance reporting: a Sharpe ratio from two years of
monthly data has a wide confidence interval, the annualization rule assumes
independent returns, and the choice of risk-free rate, target return and
benchmark changes the answer.

**Never broken:** no ratio is reported without its inputs, frequency,
annualization and sample size; ratios describe the sample period, not
future performance.

## When to use

- "What's the Sharpe / Sortino / Calmar?", "Max drawdown?"
- "Information ratio vs the benchmark?", "Tracking error?"
- Comparing several return streams on a risk-adjusted basis.

## When not to use

- Computing the returns themselves → `return-calculation`.
- Tail-loss measures → `var-cvar-estimation`.
- Whether a backtest result is robust or overfitted → statistical
  validation skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Return series (or values) with frequency | Stop and ask |
| Risk-free rate for Sharpe | Ask; if unknown, use 0 and label the result "Sharpe with zero risk-free rate" |
| Benchmark series for IR and tracking error | Ask; skip those ratios without one |

### Optional

| Input | What it improves |
|---|---|
| Target or minimum acceptable return (MAR) for Sortino | Default 0; state it |
| Whether returns are live, paper or simulated | Correct labelling |

### Data requirements and alternatives

- Report n with every ratio; fewer than 36 monthly observations (or about
  one year of daily) gives very wide intervals.
- **Code or spreadsheet:** formulas and spreadsheet forms in
  `references/performance-ratios.md`.
- **Neither:** drawdowns and ratios are feasible by hand only for short
  series; show steps or say it cannot be done reliably.
- **No file access:** the user pastes dated returns, the risk-free rate and
  benchmark returns.
- **No browsing:** not needed; the risk-free rate and benchmark come from the
  user, never from memory.

## Workflow

1. **Label the source of returns:** live, paper (hypothetical) or
   backtest (simulated). Ratios from simulations are not track records.
2. **Prepare returns** (`return-calculation`), aligned with the risk-free
   rate and benchmark at the same frequency.
3. **Drawdowns:** build the wealth index, running peak and drawdown series;
   report maximum drawdown, its peak, trough and recovery dates, the longest
   time under water, and whether the current period is in drawdown.
4. **Ratios:** Sharpe, Sortino, Calmar, tracking error, information ratio,
   each with the formula variant used (reference).
5. **Uncertainty:** standard error and approximate interval for the Sharpe
   ratio; note autocorrelation if present (first-order autocorrelation of
   returns), because √P annualization then misstates the ratio.
6. **Compare** streams only over the same period and frequency.
7. **Report** (Output).

**Stop and ask the user when:** it is unclear whether the returns are live,
paper or simulated; the risk-free rate or benchmark a ratio needs is not
given; or there are fewer than about 36 monthly (or one year of daily)
observations and the user wants to compare streams.

## Methods and decision criteria

- Sharpe uses the standard deviation of **excess** returns.
- When Sortino is shown next to Sharpe, use the same hurdle (the risk-free
  rate) for both, or show both versions: a 0% hurdle flatters Sortino in
  comparison.
- Sortino's downside deviation divides by the **total** number of
  observations, not only the negative ones; state it if a tool differs.
- Calmar: CAGR ÷ |maximum drawdown| over a stated window (often 36 months).
- Information ratio: annualized mean active return ÷ tracking error.
- **Benchmark choice:** investable, in the same asset class and currency,
  matching the strategy's universe and style, and chosen before seeing
  results. A cash benchmark is not a fair comparison for an equity
  strategy, and an index chosen after the fact because it was weak
  flatters the information ratio.
- A difference between two Sharpe ratios smaller than their combined
  uncertainty is not evidence that one stream is better.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- State risk-free rate source, MAR, benchmark, frequency, P, period, n.
- Maximum drawdown grows with sample length and frequency: compare only
  like with like.
- Simulated or paper results are labelled as such in every table.

## Output

1. **Summary table:** CAGR, annualized volatility, Sharpe, Sortino, max
   drawdown, Calmar, tracking error, information ratio, n, period, label
   (live / paper / simulated).
2. **Drawdown table:** largest drawdowns with peak, trough, recovery dates
   and depth.
3. **Uncertainty:** Sharpe interval; autocorrelation note.
4. **Conventions** and **limitations**.

## Limitations and failure conditions

- Ratios assume returns describe risk symmetrically or (Sortino) by
  downside only; neither captures rare large losses not in the sample.
- Strategies with option-like payoffs (small gains, rare large losses) show
  flattering Sharpe ratios until the loss occurs.
- Short samples make every ratio unreliable.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `return-calculation`, `volatility-estimation`,
  `var-cvar-estimation`, `correlation-beta-analysis`,
  `drawdown-analysis`, `return-distribution-analysis`
- Worked example: `examples/quantitative-analysis/performance-risk-synthetic.md`
