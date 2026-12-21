# Treatment options for missing market data

| Field | Value |
|---|---|
| Scope | Common treatments for missing prices and volume, and the bias each one introduces |
| Used by | `missing-data-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Options

| Treatment | What it does | Effect on returns and statistics | Look-ahead? | Acceptable for |
|---|---|---|---|---|
| Leave missing | Keeps the gap | Return across the gap becomes one multi-session return; fewer observations | No | Default for analysis and backtests |
| Forward-fill price | Repeats the last known price | Creates zero returns on filled days, then the whole move on the next real day. Lowers measured volatility, distorts correlations and autocorrelation | No | Valuing a holding on a day its market was closed (label the value *Stale*). Not for return statistics |
| Backward-fill | Copies the next known price backwards | As forward-fill, plus uses the future | **Yes** | Never for signals or backtests |
| Linear interpolation | Draws a straight line between known prices | Invents smooth prices; lowers volatility; uses the next real price | **Yes** | Charts labelled as interpolated only |
| Drop the date (one instrument) | Removes the row | Same as leave missing for returns, but loses other fields on that row | No | When the row has no usable fields |
| Drop the date (all instruments, intersection) | Keeps only dates every instrument has | Consistent cross-section; loses data; can bias toward calmer periods if gaps cluster in stress | No | Correlation and portfolio studies when overlap stays large |
| Fill volume with zero | Treats missing as no trading | Wrong unless zero is confirmed; distorts volume filters and liquidity | No | Only when the source confirms zero volume |
| Model-based fill (e.g. from a related instrument) | Estimates the missing price | Adds model error; results depend on the model | Depends on inputs | Specialist risk work, clearly labelled *Estimated* |

## Effects on common uses

| Use | Main danger from gaps |
|---|---|
| Daily returns and volatility | Multi-session returns mixed with one-session returns inflate variance per observation; forward-fill deflates it. Adjust by counting sessions spanned, or exclude gap returns and say so |
| Annualization | Annualizing with periods-per-year that assumes no gaps overstates or understates risk |
| Correlation | Pairwise use of different date sets can give a correlation matrix that is not internally consistent (not positive semi-definite); asynchronous closes across markets lower measured correlation |
| Indicators | Moving windows of "N rows" cover more calendar time across gaps; warm-up periods restart after long gaps |
| Backtests | Trades on missing days are impossible; stops cannot trigger on missing data; gap returns hit positions in one step |

## Multi-session return across a gap

If prices exist at sessions *t* and *t + k* (k ≥ 2) with nothing between:

```text
r(t, t+k) = P(t+k) / P(t) − 1
```

Record *k*. When comparing with one-session returns, either exclude these
returns or scale expectations: under a simple random-walk assumption, the
variance of a k-session return is about k times the one-session variance.
That assumption is itself an approximation.
