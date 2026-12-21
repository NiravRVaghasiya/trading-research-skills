# Return alignment

| Field | Value |
|---|---|
| Scope | Column layout, spreadsheet formulas and a worked check for vectorized backtests |
| Used by | `vectorized-backtest` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Spreadsheet layout (next-open fills)

Row 2 is the first bar. Cost per side is in `$K$1` (for example 0.001).

| Column | Content | Formula in row 3 |
|---|---|---|
| A | Date | |
| B | Open | |
| C | Close | |
| D | Signal known at this close (0 or 1) | your rule, using rows up to 3 only |
| E | Position after this open | `=D2` |
| F | Turnover | `=ABS(E3-E2)` |
| G | Net return | `=(1+E2*(B3/C2-1))*(1-$K$1*F3)*(1+E3*(C3/B3-1))-1` |
| H | Equity | `=H2*(1+G3)` |

Set E2 = 0 and H2 = 1. Column E pointing to the **previous** row of D is the lag.
If E3 were `=D3`, the position would earn a bar whose close it needed in order
to be decided.

## Worked check

Two synthetic bars, position opened at the second open: C(1) = 100, O(2) = 101,
C(2) = 103, p(1) = 0, p(2) = 1, cost 0.1%.

```text
R(2) = [1 + 0] × [1 − 0.001] × [1 + (103/101 − 1)] − 1
     = 0.999 × 1.019802 − 1 = +1.878%
```

The overnight rise from 100 to 101 is not earned. The close-to-close return of
3% would have overstated the result.

## Comparison of three alignments

Applied to the 40 synthetic bars in the moving-average crossover example
(three trades; final position left open without an exit cost):

| Alignment | Gross | Net, 0.1% per side |
|---|---|---|
| Next-open fills (correct) | 6.38% | 5.85% |
| Filled at the signal's own close | 6.31% | 5.78% |
| Missing lag: position earns the signal bar's return | 7.06% | 6.53% |

The gross next-open figure equals the product of the three trades'
exit ÷ entry prices, which confirms the formula. The published example shows
5.74% net because it also charges an exit cost on the open position. The
missing lag adds about 0.7 points in three trades, and nothing in the output
would reveal it.

## Portfolios

For K instruments with weights w_k set at each open:

```text
Overnight = 1 + Σ w_k(t−1) × (O_k(t)/C_k(t−1) − 1)
Intraday  = 1 + Σ w_k(t)   × (C_k(t)/O_k(t) − 1)
Cost      = c × Σ |w_k(t) − w_k(t−1)|
```

Uninvested weight earns the cash rate. The turnover term ignores drift since
the last rebalance; for infrequent rebalancing use drifted weights
w(t−1) × (1 + r_k) / (1 + R_portfolio) in place of w(t−1).

## Common mistakes

- Multiplying today's signal by today's return.
- Summing simple returns over a long period.
- Computing a z-score with the whole column's mean.
- Charging costs on entries only.
