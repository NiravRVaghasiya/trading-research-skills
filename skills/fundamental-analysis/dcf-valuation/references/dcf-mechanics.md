# DCF mechanics

| Field | Value |
|---|---|
| Scope | Free cash flow to the firm, reinvestment, cost of capital, terminal value, discounting conventions, bridge to equity, reverse DCF |
| Used by | `dcf-valuation` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Free cash flow to the firm

```text
FCFF = EBIT × (1 − t) + depreciation − capital expenditure − increase in working capital
     = NOPAT − reinvestment
Reinvestment rate = reinvestment ÷ NOPAT
Growth in NOPAT ≈ reinvestment rate × ROIC on new capital
```

The last line ties growth to investment. If the forecast grows profit faster
than reinvestment × ROIC allows, the forecast assumes improving returns: say so.

Sales-to-capital shortcut: reinvestment(t) = (revenue(t) − revenue(t−1)) ÷
sales-to-capital ratio. Use the company's history or peers for the ratio.

## Cost of capital

```text
Cost of equity (CAPM) = risk-free rate + beta × equity risk premium
After-tax cost of debt = pre-tax borrowing rate × (1 − tax rate)
WACC = E/(D+E) × cost of equity + D/(D+E) × after-tax cost of debt
```

- Weights at market values, ideally target weights.
- Risk-free rate: government bond yield in the currency of the cash flows,
  dated.
- Equity risk premium and beta: state the source and date; both are estimates
  with wide uncertainty.
- Show the effect of ±1 point on WACC.

## Terminal value

| Method | Formula | Check |
|---|---|---|
| Growth (Gordon) | FCFF(n+1) ÷ (WACC − g) | g at or below long-run nominal growth; reinvestment consistent with g |
| Exit multiple | multiple × EBITDA(n) | Implies a growth rate: compute it and judge it |

Implied growth from an exit multiple M on EBITDA: solve
M × EBITDA(n) = FCFF(n+1) ÷ (WACC − g) for g.

## Discounting

- End-year: divide year t by (1 + WACC)^t.
- Mid-year: (1 + WACC)^(t − 0.5); assumes cash arrives evenly. Discount the
  growth-method terminal value with the same exponent as the final year.
- Valuation date not at a year end: discount from the valuation date and adjust
  the first year's cash flow.

## Bridge to equity

Use the enterprise-value bridge in reverse: EV − debt − leases (if consistent) −
preferred − minorities − pension deficit + cash + associates = equity value;
divide by diluted shares.

## Worked calculation

*Synthetic,* base year revenue 990; WACC 9%; mid-year.

| Year | Revenue | NOPAT | Reinvestment | FCFF | Discount factor | Present value |
|---|---|---|---|---|---|---|
| 1 | 1,079.1 | 129.5 | 74.3 | 55.2 | 0.9578 | 52.9 |
| 2 | 1,165.4 | 139.9 | 71.9 | 67.9 | 0.8787 | 59.7 |
| 3 | 1,247.0 | 149.6 | 68.0 | 81.7 | 0.8062 | 65.8 |
| 4 | 1,321.8 | 158.6 | 62.4 | 96.3 | 0.7396 | 71.2 |
| 5 | 1,387.9 | 166.6 | 55.1 | 111.5 | 0.6785 | 75.6 |

Terminal: NOPAT(6) = 170.7; reinvestment = 170.7 × 2.5% ÷ 12% = 35.6; FCFF 135.1;
TV = 135.1 ÷ (9% − 2.5%) = 2,079.2; present value 1,410.8. EV = 325.3 + 1,410.8 =
1,736.1. Equity = 1,736.1 − 250 = 1,486.1; ÷ 97 = 15.32.

## Reverse DCF

Hold every assumption but one; solve for the value of that one which makes the
model equal the market price. Report it beside the company's history and peers.

## Common mistakes

- Terminal growth above the economy's, or ROIC above WACC forever without a
  reason.
- Real cash flows with a nominal rate, or the reverse.
- Counting cash twice: in the forecast as interest income and in the bridge.
- Using the weighted average share count from EPS.

## Source

- Sharpe, W. F. (1964). "Capital Asset Prices: A Theory of Market Equilibrium
  under Conditions of Risk." *Journal of Finance*, 19(3), 425-442.
  Bibliographic details were checked.
