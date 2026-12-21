---
name: cross-asset-analysis
description: Analyses relationships between asset classes - equities, government bonds, credit, currencies, commodities and volatility - including rolling correlations (such as the stock-bond correlation), relative performance, risk-on and risk-off behaviour, lead-lag claims and the macro drivers that change these relationships, and tests whether a claimed relationship is stable enough to rely on. Use when a user asks "why are stocks and bonds falling together?", "is the dollar driving equities?", "what does the oil move mean for inflation expectations?", "are markets risk-off?" or wants a cross-market dashboard. Not for one pair's correlation statistics alone (correlation-beta-analysis), a portfolio's diversification (portfolio-risk-decomposition) or trading a lead-lag signal without validation.
license: MIT
metadata:
  version: "0.1.1"
---

# Cross-Asset Analysis

Produces a **cross-asset map**: how major markets moved together over stated
windows, whether current relationships match their history, which macro
drivers explain the pattern, and which relationships are too unstable to
rely on. Correlations between asset classes have changed sign in the past
when the inflation and policy backdrop changed, so the map never treats a
relationship as fixed.

**Never broken:** a correlation or lead-lag pattern is described as
association. Any causal claim needs a stated mechanism and supporting
evidence, and is labelled *Interpretation*.

## When to use

- A market move that seems to involve several asset classes.
- "Are we risk-on or risk-off?"
- Checking whether a hedge (for example bonds against equities) still
  behaves as expected.
- Building a dashboard of cross-market context.

## When not to use

- Correlation or beta mathematics for one pair → `correlation-beta-analysis`.
- How much a holding adds to portfolio risk → `portfolio-risk-decomposition`.
- A trading rule from a lead-lag pattern → `strategy-hypothesis`, then
  validation skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Aligned price or yield series for at least two asset classes, same frequency and dates | Stop and ask |
| Return definition per series (price return, total return, yield change) | Ask; yields use changes, not returns |

### Optional

| Input | What it improves |
|---|---|
| Several years of history | Stability of relationships |
| Macro context (inflation, policy, cycle) | Explanation of changes |
| Event dates | Behaviour around shocks |

### Data requirements and alternatives

- **Time zones:** markets close at different times. Daily correlations
  between a market closing in Asia and one closing in New York are biased
  low; use weekly data or align closes (`timestamp-integrity`).
- **Code or spreadsheet:** rolling correlations with `=CORREL` over moving
  windows.
- **No code:** monthly returns over a few years are manageable by hand for
  two or three pairs.
- **No browsing:** works from supplied series only.
- **No file access:** the user pastes dated prices or returns for each market.

## Workflow

1. **Align the data:** common dates, same frequency, returns for prices,
   changes for yields and spreads. Record dropped dates.
2. **Compute returns and moves** over stated windows; express each against
   its own volatility (a 1% move in bonds is not a 1% move in equities).
3. **Measure co-movement:** full-period and rolling correlations (for
   example 60-day and 1-year), with the window stated.
4. **Compare current with history:** is today's relationship unusual?
   Report the range of rolling values, not only the average.
5. **Check risk-on and risk-off** behaviour with the pattern table (Methods).
6. **Explain with drivers:** growth, inflation, policy, risk appetite,
   currency. Label each explanation *Interpretation* and give the evidence.
7. **Test any lead-lag claim:** lagged correlation, sample size, and
   stability in sub-periods. Without that, label it *Unverified*.
8. **State implications** for hedges and diversification, with caveats.

**Stop and ask the user when:** series are not aligned in time, or the user
wants a causal conclusion from correlation alone.

## Methods and decision criteria

| Pattern (default reading) | Typical co-movement |
|---|---|
| Risk-off | Equities down, credit spreads wider, safe-haven currencies and government bonds up, implied volatility up |
| Risk-on | The reverse |
| Inflation shock | Equities and bonds down together; stock-bond correlation positive |
| Growth shock with stable inflation | Equities down, bonds up; stock-bond correlation negative |

| Decision | Rule (default) | User can change? |
|---|---|---|
| Relationship unusual | Current rolling correlation outside the 10th-90th percentile of its own history | Yes |
| Relationship unstable | Rolling correlation changes sign in more than one sub-period | Yes |
| Lead-lag worth testing | Lagged correlation present in at least two separate sub-periods and survives costs in a proper test | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Correlation estimates over short windows are noisy; give the window and
  number of observations.
- Correlations tend to rise in stress; diversification measured in calm
  periods overstates protection.
- Data snooping: count the pairs and lags tried before reporting the one
  that "worked".
- Total-return and price-return series give different results for bonds
  and high-dividend equities; state which.

## Output

1. **Summary:** the cross-asset pattern in two sentences.
2. **Moves table:** asset, return or change, against its volatility.
3. **Correlation table:** pairs, windows, current versus history.
4. **Pattern reading** (risk-on, risk-off, inflation or growth shock, none).
5. **Drivers,** each labelled *Interpretation* with evidence.
6. **Lead-lag claims** and their test status.
7. **Implications for hedges; limitations.**

## Limitations and failure conditions

- Relationships between asset classes depend on the policy and inflation
  regime and can reverse.
- Short samples and overlapping windows exaggerate apparent stability.
- An explanation that fits after the move is not evidence it will repeat.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `correlation-beta-analysis`, `market-regime-analysis`,
  `rates-yield-curve`, `currency-commodity-analysis`,
  `credit-liquidity-conditions`
