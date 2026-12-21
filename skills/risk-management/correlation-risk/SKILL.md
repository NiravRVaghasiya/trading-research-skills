---
name: correlation-risk
description: Analyses correlation across a portfolio's holdings and the risk that diversification fails - correlation matrices and clusters, average pairwise correlation, diversification ratio and effective number of independent bets, hidden common exposures (one theme, factor or funding source), and how portfolio volatility changes when correlations rise toward stress levels. Use when a user asks "are my holdings really diversified?", "what if everything falls together?", "how correlated is my portfolio?", "which positions are the same bet?" or "what is my diversification ratio?". Not for one pair's correlation or beta statistics (correlation-beta-analysis), relationships between asset classes in general (cross-asset-analysis) or exposure breakdown by sector (exposure-concentration).
license: MIT
metadata:
  version: "0.1.1"
---

# Correlation Analysis and Correlation Risk

Produces a **correlation risk report**: how the portfolio's holdings move
together, which positions form clusters that are effectively one bet, how
many independent bets the portfolio really has, and how much risk rises if
correlations climb in stress. Correlations measured in calm periods are the
ones most likely to fail when protection is needed.

**Never broken:** every correlation figure states its window, frequency and
number of observations, and stressed results are labelled as assumptions,
not forecasts.

## When to use

- Checking whether holdings are genuinely diversified.
- Finding positions that are the same bet.
- Measuring the effect of correlations rising.

## When not to use

- Correlation or beta mathematics for one pair → `correlation-beta-analysis`.
- Asset-class relationships and macro drivers → `cross-asset-analysis`.
- Sector, country or issuer breakdown → `exposure-concentration`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Aligned return series for the holdings (or proxies), same frequency | Stop and ask |
| Current weights | Ask; else equal weights, labelled |

### Optional

| Input | What it improves |
|---|---|
| Long history including stress periods | Calm versus stress comparison |
| Volatilities from another estimator | Robustness |
| Theme or factor tags per holding | Explaining clusters |

### Data requirements and alternatives

- Synchronous returns: markets closing at different times need weekly data
  or aligned closes (`timestamp-integrity`).
- **Code or spreadsheet:** correlation matrix (`=CORREL`), portfolio
  volatility with matrix formulas.
- **No code:** feasible by hand for three or four holdings only.
- Observations should be many more than holdings; otherwise say the matrix
  is unreliable.
- **No file access:** the user pastes holdings and a correlation matrix or a
  return table.
- **No browsing:** not needed; stressed correlations come from the user's data
  or are labelled *Estimated*.

## Workflow

1. **Align returns;** record window, frequency, observations, proxies.
2. **Compute the correlation matrix** and average pairwise correlation
   (weighted by weights if useful).
3. **Find clusters:** pairs or groups above a threshold (default 0.7); name
   the common driver if evident (*Interpretation*).
4. **Diversification measures:** diversification ratio and effective number
   of bets (Methods).
5. **Calm versus stress:** recompute in the worst periods of the sample
   (for example months when the main index fell more than 5%) and compare.
6. **Stress the matrix:** raise all correlations to a stated level (for
   example 0.8) or by a stated amount; recompute portfolio volatility.
7. **Report** clusters, measures and stressed volatility.

**Stop and ask the user when:** series are not synchronous, or the history
is shorter than the number of holdings.

## Methods and decision criteria

```text
Diversification ratio DR = Σ wᵢσᵢ ÷ σp    (1 = no diversification)
Effective number of bets (equal-weight, equal-vol, equal-correlation case):
  N_bets ≈ N ÷ (1 + (N − 1) ρ̄)
Stressed matrix: ρᵢⱼ' = ρᵢⱼ + s × (1 − ρᵢⱼ)   (s between 0 and 1; s = 1 sets all to 1)
```

*Synthetic:* 10 equal-weight holdings, each 20% volatility, average
correlation 0.3. σp = 20% × √(1/10 + 0.9 × 0.3) = 20% × √0.37 ≈ 12.2%;
N_bets ≈ 10 ÷ 3.7 ≈ 2.7. At correlation 0.8: σp = 20% × √(0.1 + 0.72) ≈ 18.1%;
N_bets ≈ 1.2.

| Reading | Rule (default) | User can change? |
|---|---|---|
| Same bet | Pairwise correlation ≥ 0.7 over the window and in stress periods | Yes |
| Weak diversification | DR below 1.2 | Yes |
| Stress-sensitive | Portfolio volatility rises more than 30% under the stressed matrix | Yes |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Sample correlations are noisy; give observation counts and, for key
  pairs, a rolling range.
- A stressed matrix must remain valid (positive semi-definite); the
  uniform-shift formula above does; arbitrary edits may not.
- Correlation measures linear co-movement; joint crashes can be worse than
  it suggests.

## Output

1. **Summary:** real diversification and the largest cluster.
2. **Correlation matrix** (or top pairs for large portfolios).
3. **Clusters** with their likely driver.
4. **Measures:** average correlation, DR, effective bets.
5. **Calm versus stress** comparison.
6. **Stressed portfolio volatility.**
7. **Limitations.**

## Limitations and failure conditions

- Correlations change with regimes and can switch sign.
- Short windows and few stress observations make stress estimates rough.
- Proxies for new or illiquid holdings may misstate co-movement.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `correlation-beta-analysis`, `cross-asset-analysis`,
  `portfolio-risk-decomposition`, `exposure-concentration`,
  `portfolio-stress-testing`
