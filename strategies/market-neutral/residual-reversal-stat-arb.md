# Residual reversal (statistical arbitrage)

| Field | Value |
|---|---|
| ID | residual-reversal-stat-arb |
| Family | market-neutral |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

After removing market and sector moves, what remains of a stock's recent
return partly reflects temporary order flow and tends to reverse. Holding many
small, hedged positions aims to collect this while diversifying away
single-stock surprises. **Falsified if** the gross return per unit of turnover
is below realistic trading costs.

## Scope

| Item | Value |
|---|---|
| Asset classes | Large, liquid, borrowable equities |
| Bar frequency | Daily |
| Typical holding period | Days |
| Universe | Point-in-time list, 200+ names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Total-return prices with delistings | Daily | Synchronous closes |
| Market and sector index returns | Daily | Sector membership as known then |
| Borrow fee and availability | Daily, or an estimate | Exclude hard-to-borrow names |
| Earnings dates | Event | Exclude ±1 session around releases |

## Signal rules

For stock i at close t, over the `W` sessions ending at t−h: regress daily
returns on market and sector returns to get coefficients and residual standard
deviation s_i. Using those coefficients, compute residuals for the last h
sessions (t−h+1 … t) and their sum U_i.

Score Q_i(t) = U_i / (s_i × √h).

**Entry (long / short):** target weights are proportional to −(Q_i − mean Q),
so recent residual losers are held long and winners short. Scores are capped
at ±3.
**Exit:** a name leaves when its target weight is zero or it becomes
ineligible.
**Signal timing:** known after close t; earliest execution is open t+1.

## Position sizing

w_i = −(Q_i − mean Q) / Σ|Q_j − mean Q| × G, with G the gross exposure. Net
currency exposure is zero by construction. Then adjust for beta and sector
neutrality (see constraints).

## Portfolio constraints

G = 200% (100% long, 100% short); |w_i| ≤ 2% of equity; portfolio beta within
±0.05; net sector weight within ±2%; trade only a fraction `g` of the gap to
target each day.

## Risk controls

- Cut G by half when the strategy's 20-day realized loss exceeds three times
  its expected 20-day volatility; restore it only after review.
- Remove any name that is halted, has a merger announced or cannot be
  borrowed.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| W | Regression window (sessions) | 60 | 60-252 | |
| h | Residual horizon (sessions) | 5 | 3-10 | Central to turnover |
| g | Trading rate per day | 25% | 10%-100% | Lower means fewer costs, older signal |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 2 bps per side, plus borrow fee (default 0.5% a year) |
| Slippage and spread (per side) | 5 bps; test 10 bps |
| Liquidity | Order ≤ 1% of average daily volume per name |
| Rebalancing | Daily, partial adjustment |

## Expected market regimes

Better: moderate to high stock-specific volatility. Worse: crowded unwinds,
when many similar portfolios sell the same positions at once.

## Known weaknesses and failure conditions

- Very high turnover: a small cost error changes the sign of the result.
- Daily closing prices include bid-ask bounce, which looks like reversal but
  cannot be traded.
- "Arbitrage" is only a name: losses can be large and sudden.

## Benchmarks

- Cash.
- The same portfolio built on plain (not residual) 5-day returns, to show
  what the factor removal adds.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Signal skipped by one day to remove bid-ask bounce.
- [ ] Break-even cost, capacity and borrow sensitivity reported.

## Example configuration

W = 60, h = 5. *Synthetic* four-stock illustration, (U, s) = (−3.0%, 1.1%), (1.2%,
0.9%), (2.0%, 1.3%), (−0.4%, 1.0%) → Q = −1.220, 0.596, 0.688, −0.179; mean −0.029.
Weights per unit of gross: +44.4%, −23.3%, −26.7%, +5.6% (sum 0, gross 100%).
The 2% cap would bind with so few names; real use needs hundreds.

## Related

- Skills: `correlation-beta-analysis`, `return-distribution-analysis`, `signal-evaluation`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Avellaneda, M. and Lee, J.-H. (2010). "Statistical arbitrage in the US equities market." *Quantitative Finance*, 10(7), 761-782.
