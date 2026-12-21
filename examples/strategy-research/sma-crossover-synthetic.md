# From idea to disposition: a moving-average crossover on synthetic bars

| Field | Value |
|---|---|
| Demonstrates | Skills `strategy-hypothesis`, `strategy-rule-specification`, `signal-evaluation`, `parameter-research`, `strategy-robustness-assessment`, `strategy-rejection` (0.1.0); strategy [sma-crossover](../../strategies/trend-following/sma-crossover.md) (0.1.0) |
| Data | **Synthetic.** 40 daily bars (open and close) from a seeded random walk with upward, downward, then upward drift, rounded to 2 decimals. The table below is the data |
| Period and frequency | 40 daily bars |
| Key assumptions | fast = 3, slow = 8 (shortened so that every step fits on a page); fills at the next open; 10 bps per side for fees and slippage together; fully invested, fractional units; no interest on cash |
| How figures were produced | Python script from the rounded table; trade 1 re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well. The data was **generated with trends in it**, so
> a trend rule is bound to look reasonable here.

## Scenario

"I want to buy when the short average crosses above the long one. Is that
worth anything?"

## Walk-through

### 1. Hypothesis (`strategy-hypothesis`)

| Field | Content |
|---|---|
| Claim | After the 3-bar average crosses above the 8-bar average, holding until it falls back earns a positive average return per trade after costs |
| Mechanism | Moves persist because others react slowly |
| Null | Mean net return per trade is zero or less |
| Smallest useful effect | 1% per trade (*Estimated*, chosen for illustration) |
| Sample needed | With a per-trade standard deviation of about 2.3% (*Derived* from the three trades below, so very rough): n ≈ (2.8 × 2.28 / 1)² ≈ 41 trades |
| Decision rule | Pass: 95% interval above zero and mean above 1%. Fail: interval below 1%. Otherwise inconclusive |

In real work the standard deviation would come from earlier data, before the
test. 41 trades are needed and 40 bars can supply only a handful, so the
honest conclusion is already visible: **this test cannot pass or fail the
idea.** It can only show the mechanics.

### 2. Rules (`strategy-rule-specification`)

- F(t) = SMA(3, t), S(t) = SMA(8, t), from closes up to t.
- **Entry:** flat, F(t) > S(t) and F(t−1) ≤ S(t−1). Buy at open t+1.
- **Exit:** long, F(t) ≤ S(t). Sell at open t+1.
- **Ambiguity found:** F is already above S on bar 8, the first bar with both
  averages. Is that an entry? Under the event rule it is **not**: no cross was
  observed. A state rule ("be long while F > S") would have bought at bar 9
  and produced a different history.

### 3. Input data and signals

Prices are *Synthetic*; averages are *Derived*.

| Bar | Open | Close | SMA(3) | SMA(8) | F > S? | Action decided at close → filled |
|---|---|---|---|---|---|---|
| 1 | 49.99 | 50.88 | — | — | — |  |
| 2 | 50.80 | 50.27 | — | — | — |  |
| 3 | 50.30 | 50.77 | 50.6400 | — | — |  |
| 4 | 50.81 | 51.23 | 50.7567 | — | — |  |
| 5 | 51.22 | 51.19 | 51.0633 | — | — |  |
| 6 | 51.12 | 51.33 | 51.2500 | — | — |  |
| 7 | 51.30 | 52.01 | 51.5100 | — | — |  |
| 8 | 52.08 | 51.67 | 51.6700 | 51.1688 | Yes | None: no cross observed |
| 9 | 51.75 | 51.91 | 51.8633 | 51.2975 | Yes |  |
| 10 | 52.04 | 52.87 | 52.1500 | 51.6225 | Yes |  |
| 11 | 52.94 | 52.28 | 52.3533 | 51.8113 | Yes |  |
| 12 | 52.36 | 51.80 | 52.3167 | 51.8825 | Yes |  |
| 13 | 51.97 | 51.75 | 51.9433 | 51.9525 | No |  |
| 14 | 51.74 | 52.86 | 52.1367 | 52.1438 | No |  |
| 15 | 52.68 | 52.66 | 52.4233 | 52.2250 | Yes | **Buy** → open 16 at 52.56 |
| 16 | 52.56 | 52.20 | 52.5733 | 52.2912 | Yes |  |
| 17 | 52.13 | 52.31 | 52.3900 | 52.3413 | Yes |  |
| 18 | 52.29 | 52.27 | 52.2600 | 52.2662 | No | **Sell** → open 19 at 52.35 |
| 19 | 52.35 | 51.25 | 51.9433 | 52.1375 | No |  |
| 20 | 51.41 | 50.93 | 51.4833 | 52.0287 | No |  |
| 21 | 50.77 | 50.42 | 50.8667 | 51.8625 | No |  |
| 22 | 50.52 | 50.68 | 50.6767 | 51.5900 | No |  |
| 23 | 50.62 | 50.53 | 50.5433 | 51.3238 | No |  |
| 24 | 50.57 | 50.81 | 50.6733 | 51.1500 | No |  |
| 25 | 50.81 | 51.06 | 50.8000 | 50.9938 | No |  |
| 26 | 50.98 | 50.52 | 50.7967 | 50.7750 | Yes | **Buy** → open 27 at 50.60 |
| 27 | 50.60 | 51.16 | 50.9133 | 50.7638 | Yes |  |
| 28 | 51.17 | 51.75 | 51.1433 | 50.8662 | Yes |  |
| 29 | 51.78 | 52.43 | 51.7800 | 51.1175 | Yes |  |
| 30 | 52.57 | 53.00 | 52.3933 | 51.4075 | Yes |  |
| 31 | 53.10 | 53.13 | 52.8533 | 51.7325 | Yes |  |
| 32 | 53.08 | 52.31 | 52.8133 | 51.9200 | Yes |  |
| 33 | 52.37 | 52.64 | 52.6933 | 52.1175 | Yes |  |
| 34 | 52.71 | 52.05 | 52.3333 | 52.3088 | Yes |  |
| 35 | 52.01 | 52.10 | 52.2633 | 52.4263 | No | **Sell** → open 36 at 51.92 |
| 36 | 51.92 | 52.85 | 52.3333 | 52.5638 | No |  |
| 37 | 52.99 | 52.55 | 52.5000 | 52.5788 | No |  |
| 38 | 52.61 | 53.70 | 53.0333 | 52.6663 | Yes | **Buy** → open 39 at 53.58 |
| 39 | 53.58 | 54.51 | 53.5867 | 52.8387 | Yes |  |
| 40 | 54.70 | 55.77 | 54.6600 | 53.2712 | Yes |  |

### 4. Trades

| Trade | Entry fill | Exit fill | Gross | Net of costs | Status |
|---|---|---|---|---|---|
| 1 | open 16 at 52.56 | open 19 at 52.35 | −0.40% | −0.60% | Closed |
| 2 | open 27 at 50.60 | open 36 at 51.92 | +2.61% | +2.40% | Closed |
| 3 | open 39 at 53.58 | close 40 at 55.77 | +4.09% | +3.88% | Open at end of data |

Net return = exit × (1 − 0.001) / (entry × (1 + 0.001)) − 1. Hand check, trade 1:
52.35 × 0.999 / (52.56 × 1.001) − 1 = 52.29765 / 52.61256 − 1 = −0.60%. ✓ The
final position is still open: it is valued at the last close, less a notional
exit cost.

### 5. Comparison with benchmarks

All figures *Derived* from synthetic data: a historical-style simulation, not
performance.

| Measure | Result |
|---|---|
| Strategy, compounded net | 5.74% |
| Buy-and-hold from open 10, the first possible fill, same costs | 6.95% |
| Time invested | 14 of 31 bars (45%) |
| Same average exposure, held throughout | about 3.1% |
| Strategy without its best trade | 1.79% |

The strategy earned **less than buy-and-hold**, and more than a constant mix of
the same average exposure. Three trades cannot tell skill from luck.

### 6. Signal check (`signal-evaluation`)

Three entry events, mean net return 1.89%, standard deviation 2.28%. With n = 3 the
95% interval uses t = 4.30: 1.89 ± 4.30 × 2.28 / √3 = **−3.8% to 7.6%**. Grade: *Not
assessable* (far fewer than 30 independent events).

### 7. Parameters (`parameter-research`)

| fast / slow | Trades | Net return |
|---|---|---|
| 2 / 8 | 4 | +5.18% |
| 3 / 8 (specified) | 3 | +5.74% |
| 4 / 8 | 2 | +5.19% |
| 3 / 6 | 3 | +7.07% |
| 3 / 10 | 2 | +8.05% |

All five cells are positive, because the data was built with trends, and the
best is not the one specified. Switching to 3/10 now would be choosing after
seeing the answer. Each cell has under 30 trades, so all are marked
unreliable. Trials so far: 5.

### 8. A timing error, for comparison

Filling at the **open of the signal bar**, before the close that creates the
signal, gives 6.71% instead of 5.74%. Nothing in the result looks suspicious;
only the timeline reveals that the trades were impossible.

## Output

| Item | Result |
|---|---|
| Disposition (`strategy-robustness-assessment`) | **Insufficient evidence** |
| Decision (`strategy-rejection`) | **Pause:** inconclusive, neither passed nor failed. About 41 independent trades needed |
| Checked | Signal timing; costs included; benchmarks; five parameter settings |
| Not checked | Other cost levels, one-bar delay, other instruments, out-of-sample data, any real market |
| Strategy status | Remains *Defined*, not *Under research*: synthetic data demonstrates the steps and is not a valid test of any market |

## What to notice

- **The sample-size step came first** and already answered the question. The
  remaining steps could not change it.
- **The wording of a rule created or removed a trade** (bar 8). Event and
  state rules are different strategies.
- **Two benchmarks, two messages.** Buy-and-hold won outright; at equal
  exposure the strategy was ahead. Report both.
- **A higher return was one parameter change away.** That is what overfitting
  looks like from the inside.
