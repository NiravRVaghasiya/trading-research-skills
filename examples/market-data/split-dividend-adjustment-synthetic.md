# Adjusting a synthetic series for a split and a dividend

| Field | Value |
|---|---|
| Demonstrates | Skill `corporate-action-adjustments` 0.1.0 |
| Data | **Synthetic.** Closes from [data-quality-audit-synthetic.md](data-quality-audit-synthetic.md), 2026-01-14 to 2026-01-23. The corporate actions are also synthetic |
| Period and frequency | 8 daily closes |
| Key assumptions | Multiplicative back-adjustment; total return assumes the dividend is reinvested at the ex-date close; no taxes |
| How figures were produced | Python script; factors and the ex-date returns re-checked by hand |
| Date written | 2026-12-20 |

> This example shows a method. It is not evidence that any strategy or
> security will perform well.

## Scenario

After the audit, the user confirms: "SYNTH had a 2-for-1 split with ex-date
2026-01-19, and paid a cash dividend of 0.40 per share with ex-date
2026-01-22. I want returns for a backtest."

## Input data

Unadjusted closes (*Synthetic*): 104.20, 104.80, 105.10, 52.90, 53.10,
53.30, 53.40, 53.70 for 14, 15, 16, 19, 20, 21, 22, 23 January 2026.

Events (*User-provided*, synthetic):

| Ex-date | Type | Terms | Status |
|---|---|---|---|
| 2026-01-19 | Split | 2-for-1 | Confirmed by user |
| 2026-01-22 | Cash dividend | 0.40 | Confirmed by user |

## Walk-through

1. **Series for the use.** A backtest of returns needs split-and-dividend
   adjusted prices or a total-return series.
2. **Adjustment status.** Unadjusted: the split shows as a jump (audit P2).
3. **Factors.**
   - Split: F = 1/2 = 0.5.
   - Dividend: P(t−1) is the 2026-01-21 close, 53.30.
     F = 1 − 0.40 / 53.30 = **0.992495** (rounded to 6 places).
   - Cumulative factor: dates before 2026-01-19 get 0.5 × 0.992495 =
     0.496248; dates 19–21 January get 0.992495; dates from 22 January get 1.
4. **Adjusted series and returns** (below).
5. **Total return** uses unadjusted prices, the split ratio, and adds the
   0.40 dividend on the ex-date.
6. **Check.** No split-like jump remains; on days without events, all three
   return columns agree.

## Output

| Date | Close (unadj.) | Cum. factor | Adj. close | Unadj. return | Adj. return | Total return |
|---|---|---|---|---|---|---|
| 2026-01-14 | 104.20 | 0.496248 | 51.7090 | — | — | — |
| 2026-01-15 | 104.80 | 0.496248 | 52.0068 | +0.5758% | +0.5758% | +0.5758% |
| 2026-01-16 | 105.10 | 0.496248 | 52.1556 | +0.2863% | +0.2863% | +0.2863% |
| 2026-01-19 | 52.90 | 0.992495 | 52.5030 | **−49.6670%** | +0.6660% | +0.6660% |
| 2026-01-20 | 53.10 | 0.992495 | 52.7015 | +0.3781% | +0.3781% | +0.3781% |
| 2026-01-21 | 53.30 | 0.992495 | 52.9000 | +0.3766% | +0.3766% | +0.3766% |
| 2026-01-22 | 53.40 | 1.000000 | 53.4000 | +0.1876% | **+0.9452%** | **+0.9381%** |
| 2026-01-23 | 53.70 | 1.000000 | 53.7000 | +0.5618% | +0.5618% | +0.5618% |

All prices and returns are *Derived* from synthetic inputs.

Cumulative return 14 → 23 January: unadjusted **−48.46%** (wrong for a
backtest); adjusted **+3.85%**; total return **+3.84%**.

**Hand check, 2026-01-19:** adjusted previous close = 105.10 × 0.5 = 52.55
(before the dividend factor, which applies to both days and cancels);
52.90 / 52.55 − 1 = +0.666%. ✓

**Hand check, 2026-01-22:** adjusted return = 53.40 / (53.30 × 0.992495) −
1 = 53.40 / 52.90 − 1 = +0.9452%. Total return = (53.40 + 0.40) / 53.30 − 1
= +0.9381%. ✓

**Distortion warning.** In the adjusted series the 16 January close is
52.16, but SYNTH actually traded at 105.10 that day. A rule such as "buy
only above 100" gives different answers on adjusted and unadjusted data.

## What to notice

- The unadjusted series turns a small gain into a 48% "loss".
- The two dividend-aware methods differ slightly on the ex-date (0.0071
  percentage points here) because one scales earlier prices and the other
  adds cash. Either is acceptable if stated.
- Adding the dividend event changed every earlier adjusted price. An
  adjusted series must record the last event included.
