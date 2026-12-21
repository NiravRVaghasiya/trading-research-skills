# Limit policy template

| Field | Value |
|---|---|
| Scope | A starting template for a user's risk-limit policy, with illustrative values |
| Used by | `risk-limits` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

> Every threshold below is **illustrative**. It is a starting point for the
> user to replace, not a recommendation. Suitable limits depend on the
> user's objectives, capital, horizon, obligations and experience.

## Policy header

| Item | Entry |
|---|---|
| Portfolio | Name and scope |
| Owner | Who sets and changes the policy |
| Base currency | |
| Review frequency | For example quarterly |
| Exceptions | Who may approve, for how long, how recorded |
| Version and date | |

## Limits

| # | Limit | Measure | Illustrative threshold | Warning | Frequency | Breach response (user defines) | Skill |
|---|---|---|---|---|---|---|---|
| 1 | Single position | Market value ÷ capital | 10% | 8% | Daily | Reduce to threshold within N days | `exposure-concentration` |
| 2 | Single issuer (look-through) | Σ issuer exposure ÷ capital | 15% | 12% | Weekly | Reduce or document exception | `exposure-concentration` |
| 3 | Sector or asset class | Exposure ÷ capital | 30% | 24% | Weekly | Review | `exposure-concentration` |
| 4 | Gross exposure | Σ\|exposure\| ÷ equity | 150% | 120% | Daily | Reduce | `leverage-risk` |
| 5 | Margin distance | Portfolio fall to margin call | ≥ 30% | 36% (warn when below) | Daily | Reduce leverage | `leverage-risk` |
| 6 | Volatility | Annualised, stated estimator | 12% | 9.6% | Weekly | Scale down | `volatility-targeting` |
| 7 | Expected shortfall | 97.5%, 1-day, historical | 2.5% of capital | 2.0% | Daily | Review | `var-cvar-estimation` |
| 8 | Stress loss | Worst scenario in the standard set | 20% | 16% | Monthly | Hedge or reduce | `portfolio-stress-testing` |
| 9 | Drawdown | From peak, time-weighted | 15% | 10% | Daily | Halve risk until recovered to 10% | `drawdown-analysis` |
| 10 | Liquidity | Share exitable in 5 days, stressed | ≥ 80% | 85% (warn when below) | Monthly | Reduce illiquid positions | `liquidity-risk` |
| 11 | Concentration | Effective number of holdings | ≥ 10 | 12 (warn when below) | Monthly | Review | `exposure-concentration` |
| 12 | Risk per trade | Loss at stop ÷ capital | 1% | | Per trade | Resize | `position-sizing` |
| 13 | Counterparty | Unprotected exposure per counterparty ÷ capital | 10% | 8% | Quarterly | Move assets | `counterparty-risk` |

For limits where lower is worse (rows 5, 10, 11), the warning sits above
the threshold.

## Consistency checks

- Position caps × number of holdings ≥ 100% if fully invested.
- A drawdown limit tighter than typical drawdowns at the volatility limit
  will breach often; compare with `drawdown-analysis` plausible ranges.
- Leverage allowed ⇒ margin-distance and liquidity limits present.
- Every limit has a data source and a breach response.

## Breach record

| Field | Entry |
|---|---|
| Limit | |
| Date found | |
| Value and threshold | |
| Cause | |
| Response taken (by the user) | |
| Back within limit on | |
| Exception approved by, until | |
