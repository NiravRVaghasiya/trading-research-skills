# Return formulas

| Field | Value |
|---|---|
| Scope | Simple, log, total, cumulative, annualized and portfolio returns; returns across gaps; rolling windows |
| Used by | `return-calculation` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Period returns

```text
Simple:        R(t) = P(t) / P(t−1) − 1
Total:         R(t) = (P(t) + D(t)) / P(t−1) − 1          D = cash dividend with ex-date t
Log:           r(t) = ln(P(t) / P(t−1)) = ln(1 + R(t))
Back to simple: R = exp(r) − 1
```

Spreadsheet (prices in B from row 2), row 3: simple `=B3/B2-1`; log
`=LN(B3/B2)`.

## Over time

```text
Cumulative (simple) = Π (1 + R(t)) − 1 = exp(Σ r(t)) − 1
CAGR = (Ending value / Starting value)^(1 / years) − 1
     = (Π (1 + R(t)))^(P / N) − 1          N periods, P periods per year
Arithmetic annualized mean ≈ mean(R) × P
```

Spreadsheet: cumulative `=PRODUCT(1+C3:C100)-1` (array in some versions);
CAGR `=(B100/B2)^(1/years)-1`.

**Worked check (synthetic):** returns +10%, −10% → cumulative 1.10 × 0.90 −
1 = −1.0%; arithmetic mean 0%; geometric mean per period
(0.99)^(1/2) − 1 = −0.50%.

## Across assets (one period)

```text
Portfolio simple return = Σ w(i) × R(i)      weights at the start of the period, summing to 1
```

Log returns do **not** combine across assets this way.

Weights drift: w(i, t+1) = w(i, t) × (1 + R(i, t)) / (1 + R_portfolio(t)),
until rebalanced.

## Returns across gaps

If the previous observation is k periods earlier, R = P(t) / P(t−k) − 1 is a
k-period return. Either exclude it from per-period statistics, or keep it
and record k. Never divide it by k and treat the parts as observations.

## Account flows

- **Time-weighted return:** compound sub-period returns between flows;
  measures the manager or strategy.
- **Money-weighted return (IRR):** the rate that sets the present value of
  all flows and the ending value equal to zero; measures the investor's
  experience. They differ when flows are large or badly timed.

## Rolling windows

```text
Rolling statistic at t = f(R(t−w+1) .. R(t))    window w, using data up to t only
```

State w, step (usually 1), and the minimum number of observations
required; rolling windows overlap, so consecutive values are highly
dependent and must not be treated as independent observations.

## Periods per year

Daily: actual trading sessions (often 252 by convention for US equities);
weekly 52; monthly 12; 365 for markets open every day. State the choice.
