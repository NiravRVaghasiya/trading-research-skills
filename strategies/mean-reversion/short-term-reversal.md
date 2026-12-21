# Short-term reversal

| Field | Value |
|---|---|
| ID | short-term-reversal |
| Family | mean-reversion |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | 2026-12-20 |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

After an unusually large multi-day fall without lasting news, part of the
move may reflect temporary selling pressure; those who supply liquidity are
paid when the price recovers. **Falsified if** the average rebound is smaller
than the cost of trading it, or comes only from a few crisis days.

## Scope

| Item | Value |
|---|---|
| Asset classes | Large, liquid equities and index funds |
| Bar frequency | Daily |
| Typical holding period | One to ten sessions |
| Universe | Point-in-time list of the most liquid names |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| Open and close, adjusted | Daily | Include delisted names: failures fall and do not rebound |
| Earnings dates | Event | To exclude news-driven falls |

## Signal rules

Z(t) = ln(C(t) / C(t−5)) / (σ × √5), where σ is the standard deviation of
daily log returns over the 60 sessions **ending at t−5**, so the fall itself
does not inflate σ.

**Entry (long):** flat, Z(t) < −z_in, C(t) > SMA(200, t), and no earnings
release in the past five sessions or scheduled for the next ten.
**Entry (short):** not used.
**Exit (first that occurs, at close t):** Z(t) ≥ 0; or `max_hold` sessions
held.
**Signal timing:** known after close t; earliest execution is open t+1.

## Position sizing

Equal slots: 1 / `slots` of equity per position.

## Portfolio constraints

At most 10 slots, at most 3 in one sector; no leverage. If there are more
signals than slots, take the lowest Z first.

## Risk controls

- The time exit is the main control. A tight price stop works against the
  hypothesis; test any stop as a separate variant.
- No new entries when more than 30% of the universe signals on the same day:
  that is a market-wide shock, not single-name pressure.

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| z_in | Entry threshold | 2.0 | 1.5-3.0, step 0.5 | Higher means fewer trades |
| Return window | Sessions | 5 | 3-10 | |
| max_hold | Time exit (sessions) | 10 | 3-15 | |
| Trend filter | SMA length | 200 | On / off | Report both |

## Execution assumptions

[Shared conventions](../README.md#shared-conventions) apply. Cost figures are
*Estimated* placeholders: replace them with your own.

| Item | Assumption |
|---|---|
| Order type and timing | Market order at the earliest execution time stated under Signal rules |
| Fees (per side) | 5 bps |
| Slippage and spread (per side) | 10 bps; test 20 bps |
| Liquidity | Order ≤ 1% of 20-day average daily volume |
| Rebalancing | None; exits as above |

## Expected market regimes

Better: volatile but range-bound markets. Worse: sustained declines, where
"cheap" keeps getting cheaper.

## Known weaknesses and failure conditions

- Many small gains and occasional large losses: win rate and Sharpe ratio
  flatter it until a crash is in the sample.
- Small average gain per trade, so results are very sensitive to costs and
  fills.
- Close-based signals filled at the same close would be look-ahead.

## Benchmarks

- Equal-weighted universe at the strategy's average exposure.
- Random entry dates in the same names with the same holding time.

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.
- [ ] Worst single trade, worst week and loss distribution reported.
- [ ] Break-even cost reported next to the assumed cost.

## Example configuration

Defaults. *Synthetic:* C(t−5) = 100, C(t) = 95, σ = 1.0% daily. Z = ln(0.95) /
(0.010 × 2.236) = −0.0513 / 0.02236 = −2.29 < −2.0 → buy at open t+1 if the
trend and earnings conditions also hold.

## Related

- Skills: `return-distribution-analysis`, `signal-evaluation`, `strategy-family-research`
- Rule conventions: [strategies/README.md](../README.md#shared-conventions)
- Background on the hypothesis (not evidence for these exact rules):
  - Jegadeesh, N. (1990). "Evidence of Predictable Behavior of Security Returns." *Journal of Finance*, 45(3), 881-898.
