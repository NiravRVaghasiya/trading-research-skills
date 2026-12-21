---
name: market-regime-analysis
description: Describes the current or historical market regime across a few stated dimensions - growth and inflation direction, policy stance, credit conditions, volatility level, trend and cross-asset correlation - using point-in-time rules with default thresholds, persistence checks and episode counts, and states how confident the label is and what would change it. Use when a user asks "what regime are we in?", "is this a high-volatility regime?", "are we in stagflation?" or wants dated regime labels for historical research. Not for splitting a strategy's results by regime or judging a regime filter (strategy-regime-analysis), the business-cycle phase alone (business-cycle-analysis) or forecasting the next regime.
license: MIT
metadata:
  version: "0.1.1"
---

# Market Regime Analysis

Produces a **regime label set**: for each chosen dimension, the current
state, the rule and data used, how long the state has lasted, and how firmly
the evidence supports it; and, for research, a dated history of labels that
uses only information available at each date. A regime is a simplification;
its value is in making assumptions explicit, not in predicting the future.

**Never broken:** every label in a history is assigned from data released
**before** the label's start date, with macro data in its first-release or
point-in-time form. Labels made with hindsight are marked *Descriptive only*.

## When to use

- "What kind of market is this?"
- Context for a strategy, portfolio or thesis.
- Building dated regime labels for later analysis.

## When not to use

- How a strategy performed in each regime, or whether to add a regime
  filter → `strategy-regime-analysis` (it uses labels like these).
- Recession or expansion only → `business-cycle-analysis`.
- Trend or volatility of one instrument only → `trend-analysis`,
  `volatility-analysis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| The question and which dimensions matter (at most three by default) | Ask; else use growth-inflation and volatility |
| Data for each chosen dimension, dated, with release dates for macro series | Stop and ask for that dimension; mark it *Unavailable* |

### Optional

| Input | What it improves |
|---|---|
| Long history (10+ years) | Persistence and episode counts |
| User-defined thresholds set before seeing results | Fit to the user's purpose |

### Data requirements and alternatives

- **Code or spreadsheet:** label with formulas that look only backward
  (moving windows ending at each date).
- **No code:** monthly labels over a few years are manageable by hand.
- **No browsing:** works from supplied data only.
- **No file access:** the user pastes the dated series used to label regimes.

## Workflow

1. **Choose dimensions** from the Methods table; fewer dimensions give
   fewer empty combinations.
2. **Fix the rules and thresholds** before looking at any performance data.
3. **Assign the current label** for each dimension, with the latest data
   date and release date.
4. **Check persistence:** how long the current state has lasted and how
   long states usually last. A state that flips often is weak context.
5. **Check agreement** between dimensions (for example falling growth with
   tightening credit) and conflicts.
6. **For a history,** label each period using only data known before it
   starts; count episodes (unbroken runs) per label, not only days.
7. **State confidence:** firm when the measure is far from its threshold
   and has held for several periods; borderline when close to a threshold.
8. **List triggers:** which readings would change each label.

**Stop and ask the user when:** thresholds are to be tuned on the same
results they will later explain, or the user wants a forecast of the next
regime.

## Methods and decision criteria

| Dimension | States | Default rule |
|---|---|---|
| Growth | Rising / falling | Leading or coincident composite above or below its value 6 months earlier, first-release data |
| Inflation | Rising / falling | Core inflation year-on-year above or below its value 6 months earlier |
| Growth × inflation | Four quadrants | Combine the two rows above (for example falling growth with rising inflation: *stagflationary*) |
| Policy stance | Tightening / easing / on hold | Direction of the policy rate over 6 months and implied path |
| Credit | Easing / tightening | `credit-liquidity-conditions` overall reading |
| Volatility | Low / middle / high | 20-day realised volatility of the main index against the 33rd and 67th percentiles of its **previous** 3 years |
| Trend | Up / down | Index close above or below its 200-day moving average |
| Correlation | Diversifying / not | 1-year rolling stock-bond correlation below or above zero |

Persistence rule (default): require a new state to hold for two
observations (two months for macro, five days for market data) before the
label changes. This reduces flicker and delays changes; accept the delay.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- No full-sample percentiles, smoothed model probabilities that use later
  data, or revised macro series in a history used for decisions.
- Count every regime definition tried; report all states, not only the
  interesting one.
- Few episodes per state mean low confidence regardless of the number of
  days.
- Regime-switching statistical models are allowed only with their
  filtered (real-time) probabilities, named and labelled *Estimated*.

## Output

1. **Summary:** current label set in one line, with confidence.
2. **Dimension table:** state, rule, latest value, data and release dates,
   duration, confidence.
3. **Agreement and conflicts.**
4. **History** (if requested): dated labels, episode counts, timing method.
5. **Triggers** for change.
6. **Limitations.**

## Limitations and failure conditions

- Boundaries are arbitrary; the transitions are where labels are least
  useful.
- Rare states (for example high inflation in recent decades for many
  countries) have few episodes in typical samples.
- A label describes the present; it does not say which regime comes next.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `strategy-regime-analysis`, `business-cycle-analysis`,
  `macro-indicator-analysis`, `cross-asset-analysis`,
  `credit-liquidity-conditions`
