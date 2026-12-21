# Regime definitions

| Field | Value |
|---|---|
| Scope | Simple, real-time definitions of market regimes with default thresholds |
| Used by | `strategy-regime-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

All labels use data up to close t and apply from bar t+1. Thresholds are
conventions and can be changed, but only before seeing strategy results.

| Dimension | States | Rule |
|---|---|---|
| Direction | Up / down | C(t) above or below SMA(200, t) |
| Trend strength | Trending / ranging | ADX(14, t) ≥ 25 / < 20; between them: keep the previous label |
| Volatility | Low / middle / high | 20-day realized volatility against the 33rd and 67th percentiles of its **previous** 3 years |
| Drawdown | Normal / stress | Market less than 10% / at least 10% below its highest close to date |
| Correlation | Low / high | Average pairwise 60-day correlation against its median over the previous 3 years |
| Rates | Rising / falling | 10-year yield above or below its level 6 months earlier |
| Growth or inflation | By indicator | Use the value **as first published**, from its release date |

## Avoiding flicker

A label that changes every few days is useless for a filter. Use two
thresholds (as for ADX above), or require the new state to hold for five
closes. Either way the label changes later: accept that delay in the test.

## Counting episodes

An episode is an unbroken run of one label. *Synthetic:* labels over 12 months,
U U U D D U U U U D U U → "U" covers 9 months in 3 episodes; "D" covers 3 months in
2 episodes. Statements about "D" rest on two observations.

## Common mistakes

- Terciles computed on the whole sample, which use the future.
- Defining a bear market as "from peak to trough": both dates are known only
  afterwards.
- Using the strategy's own losses to define the regime.
- Macro series in revised form.
