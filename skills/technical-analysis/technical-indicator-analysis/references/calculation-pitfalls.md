# Indicator calculation pitfalls

| Field | Value |
|---|---|
| Scope | Smoothing methods, seeding, warm-up, verification and look-ahead traps common to technical indicators |
| Used by | `technical-indicator-analysis` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Smoothing methods

| Method | Recursion | Weight on newest value | Seed |
|---|---|---|---|
| Simple moving average SMA(n) | Mean of the last n values | 1/n | None needed after n values |
| Exponential moving average EMA(n) | EMA(t) = α·x(t) + (1 − α)·EMA(t−1), α = 2/(n + 1) | 2/(n + 1) | Commonly the SMA of the first n values; some tools seed with the first value |
| Wilder smoothing RMA(n) (also "smoothed MA") | RMA(t) = (RMA(t−1)·(n − 1) + x(t)) / n, i.e. α = 1/n | 1/n | SMA of the first n values |

Wilder smoothing with period n uses the same weights as an EMA with period
2n − 1 (seeds may differ, so early values can still differ). RSI, ATR
and ADX are defined with Wilder smoothing; some tools substitute EMA or SMA,
which changes values.

## Warm-up

| Indicator type | Minimum bars before the first value | Bars before values stop depending on the seed (rule of thumb) |
|---|---|---|
| SMA(n) | n | n |
| EMA(n) | n (with SMA seed) | about 3–4 × n |
| Wilder RMA(n): RSI | n + 1 closes (n changes) | about 10 × n for agreement to a few decimals |
| Wilder RMA(n): ATR | n bars if the first true range is H − L; n + 1 otherwise | about 10 × n |
| ADX(n) | about 2n | about twice RSI (two smoothing stages): 250+ bars for n = 14 |
| MACD(12, 26, 9) | 26 + 9 − 1 = 34 | about 100+ |

Discard values from the warm-up period, or label them *unstable*.

## Why two tools disagree

1. Different smoothing (Wilder vs EMA vs SMA).
2. Different seed or start date: recursive indicators depend on all history
   loaded.
3. Different price input: close vs adjusted close; typical price (H+L+C)/3.
4. Population vs sample standard deviation (Bollinger Bands).
5. Inclusion of the current, incomplete bar.
6. Session definition (extended hours, daily boundary).

Report the specification; differences explained by these are not errors.

## Verification

- Recompute the last value from the previous value and the newest bar using
  the recursion above.
- For an SMA, recompute the mean of the last n inputs.
- Check bounds: RSI, Stochastic, MFI and ADX lie between 0 and 100; ATR and
  bandwidth are non-negative.

## Look-ahead and repainting traps

| Trap | Example | Fix |
|---|---|---|
| Channel includes the current bar | "Close above the 20-day high" where the high includes today: a close can never exceed a high that includes it | Compute channels and levels through the previous bar |
| Unfinished bar treated as final | Intraday RSI read as the daily value | Mark the last bar incomplete |
| Centred or zero-lag smoothing | Filters that use future values to centre the curve | Use only trailing calculations for anything evaluated historically |
| Swing points and pivots | A swing high is known only after the following bars confirm it | Date the swing at its confirmation bar, not its peak bar |
| Full-sample normalisation | Scaling an indicator by the whole history's mean or range | Use trailing windows only |
