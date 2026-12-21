# A three-fund portfolio: risk budget, stress test and limit check

| Field | Value |
|---|---|
| Demonstrates | Skills `exposure-concentration`, `risk-budgeting`, `correlation-risk`, `portfolio-stress-testing` (with reference `scenario-design.md`), `risk-limits` (with reference `limit-policy-template.md`) (0.1.0) |
| Data | **Synthetic.** Three made-up funds with invented values, volatilities, correlations and sensitivities. No real fund is described |
| Period and frequency | One valuation date; annualised volatilities |
| Key assumptions | Volatilities and correlations as given, not estimated from data; linear sensitivities; funds deal daily but no volume data supplied; the user's limits are the illustrative template values |
| How figures were produced | Python (standard library) from the tables below; stress losses re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well, and it is not a recommendation.

## Scenario

"My portfolio is half equities and half bonds, so it feels balanced. I want
about 70% of my risk in equities. Am I there, what happens in a crash, and
am I inside my limits?"

## Input data (*Synthetic*)

| Fund | Value | Weight | Volatility | Sensitivity |
|---|---|---|---|---|
| Equity fund | 500,000 | 50% | 16% | Beta 1.0 |
| Government bond fund | 300,000 | 30% | 6% | Duration 7 |
| Corporate bond fund | 200,000 | 20% | 5% | Duration 5, spread duration 5 |

Correlations: equity-government −0.2; equity-corporate 0.4;
government-corporate 0.5. User's risk budget: equities 70%, government
15%, corporate 15% of total volatility.

## Walk-through

1. **Exposure and concentration** (`exposure-concentration`). Three lines;
   H = 0.25 + 0.09 + 0.04 = 0.38, effective number 2.6. The funds were not
   looked through: issuer exposure is *Not checked*. Capital split is 50%
   equity, 50% bonds (*Measured*).
2. **Risk contributions** (`risk-budgeting`, step 3). Portfolio volatility
   √(wᵀΣw) = 8.4%. Contributions: equity 7.65 points (91%), government 0.15
   (2%), corporate 0.61 (7%). Half the capital carries nine-tenths of the
   risk.
3. **Against the budget** (step 4): equity +21 points over its 70% budget;
   government −13; corporate −8. All outside a 5-point band.
4. **Cause** (step 5): not drift or a volatility change, but the starting
   weights themselves; the budget was never met.
5. **Weights that meet the budget** (step 6, iteration): equity 32%,
   government 43%, corporate 25%. Portfolio volatility falls to 6.1%. These
   weights are an illustration of what the budget implies, not a
   recommendation; turnover would be 18% of capital.
6. **Correlation check** (`correlation-risk`). Diversification ratio =
   (0.5×16 + 0.3×6 + 0.2×5) ÷ 8.4 = 10.8 ÷ 8.4 ≈ 1.28. With correlations
   moved halfway to 1 (s = 0.5): volatility 9.7%, up 15%.
7. **Stress test** (`portfolio-stress-testing`, scenario "Equity crash",
   from `scenario-design.md`): equities −30%, yields −50 bp, spreads
   +200 bp. Loss −154,500 (−15.5%). With yields unchanged: −170,000 (−17.0%).
   Reverse stress against a 20% limit: k ≈ 1.29 (1.18 without the bond
   rally).
8. **Limit check** (`risk-limits`, template values as the user's limits).

| Limit | Value | Threshold | Utilisation | Status |
|---|---|---|---|---|
| Volatility | 8.4% (*Derived*) | 12% | 70% | Within |
| Stress loss | 15.5% (*Derived*); 17.0% without bond rally | 20% | 78% / 85% | Within / **Warning** |
| Effective number of holdings | 2.6 (line level) | ≥ 10 | | **Breach** at line level; *Not checked* after look-through |
| Single issuer | Unknown | 15% | | *Not checked* (funds not looked through) |
| Liquidity, 5 days stressed | Unknown | ≥ 80% | | *Not checked* (no volume or dealing data) |

## Output

| Item | Entry |
|---|---|
| Summary | Equities carry 91% of risk against a 70% budget. Crash-scenario loss 15.5-17.0%, near the 16% warning level. Three limits could not be checked |
| Risk budget | Over in equities by 21 points; meeting it implies about 32/43/25 weights and 6.1% volatility (illustration) |
| Diversification | Ratio 1.28; volatility +15% if correlations move halfway to 1 |
| Stress | Worst tested scenario −15.5% (bond rally assumed) or −17.0% (no rally); limit breached by a scenario about 1.2-1.3 times as large |
| Limits | Volatility within; stress within or warning depending on the bond assumption; concentration breached at line level |
| Not checked | Issuer look-through, liquidity |
| Labels | All inputs *Synthetic*; all results *Derived*; weights for the budget are an illustration |

## What to notice

- **Equal capital is not equal risk.** The "balanced" portfolio is mostly an
  equity bet.
- **One assumption moves the stress result across a warning level.**
  Whether government bonds rally in a crash is a choice, and it is shown both
  ways.
- **The concentration limit is mis-specified for funds.** Effective number of
  lines says little when each line is a diversified fund; the policy needs a
  look-through version. `risk-limits` step 2 (consistency) should catch this.
- ***Not checked* is not *Within*.** Three limits have no data; the dashboard
  says so.
