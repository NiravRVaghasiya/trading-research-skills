# Adjustment methods

| Field | Value |
|---|---|
| Scope | Price adjustment factors for common equity corporate actions; back-adjustment; total return; a note on futures rolls |
| Used by | `corporate-action-adjustments` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

Providers use different methods, especially for dividends, spin-offs and
rights issues. State the method used and expect small differences from any
provider's adjusted series.

## Notation

- *t* = ex-date (first session the price trades without the entitlement).
- *P(t−1)* = unadjusted close on the session before the ex-date.
- *F* = price adjustment factor for one event; prices **before** the
  ex-date are multiplied by *F*.

## Factors by event

| Event | Factor F | Notes |
|---|---|---|
| Split N-for-1 (e.g. 2-for-1) | 1 / N | Earlier volume is multiplied by N |
| Reverse split 1-for-N | N | Earlier volume is divided by N |
| Ratio split a-for-b (e.g. 3-for-2) | b / a | — |
| Cash dividend D | 1 − D / P(t−1) | D in the price's currency; the most common multiplicative method |
| Rights issue: n new shares per N held at subscription price S, cum-rights price P(t−1) | TERP / P(t−1), with TERP = (N × P(t−1) + n × S) / (N + n) | TERP = theoretical ex-rights price |
| Spin-off: q new shares per share, new company's price V on the ex-date | 1 − q × V / P(t−1) | Several methods exist; the value of V used is a choice |
| Symbol change, merger, delisting | No price factor | Link history to the right identifier; record delisting or cash-out value |

## Back-adjustment

For each date *d*, the cumulative factor is the product of the factors of
all events with ex-date **after** *d*:

```text
Adjusted price(d) = Unadjusted price(d) × Π F(events with ex-date > d)
```

The latest prices are unchanged (factor 1). Every new event changes all
earlier adjusted prices, so record the date of the last event included.

## Worked calculation (synthetic numbers)

**2-for-1 split.** P(t−1) = 100.00, P(t) = 51.00. F = 1/2.

- Unadjusted return on ex-date: 51.00 / 100.00 − 1 = **−49.00%** (false).
- Adjusted P(t−1) = 100.00 × 0.5 = 50.00; return 51.00 / 50.00 − 1 = **+2.00%**.

**Cash dividend.** P(t−1) = 50.00, D = 0.50, P(t) = 49.80.
F = 1 − 0.50 / 50.00 = 0.99.

- Price return: 49.80 / 50.00 − 1 = **−0.40%** (ignores the dividend).
- Adjusted-price return: 49.80 / (50.00 × 0.99) − 1 = 49.80 / 49.50 − 1 = **+0.6061%**.
- Total return, dividend counted on the ex-date: (49.80 + 0.50) / 50.00 − 1 = **+0.6000%**.

The multiplicative method and the simple total return differ slightly
(0.0061 percentage points here) because the first effectively scales the
earlier price rather than adding the cash. Both are accepted; state which
is used.

**Rights issue.** 1 new share per 4 held at S = 8.00, P(t−1) = 10.00.
TERP = (4 × 10.00 + 1 × 8.00) / 5 = 9.60. F = 9.60 / 10.00 = 0.96.

## Total return series

```text
Total return(t) = (P(t) + D(t)) / P(t−1) − 1
```

where D(t) is the cash dividend with ex-date *t* (0 on other days).
Chaining these returns assumes dividends are reinvested at the ex-date
close. Tax and timing of actual payment are ignored; say so.

## Checking a provider's adjustment

Where both series exist: implied cumulative factor(d) = Adjusted(d) /
Unadjusted(d). Between events it should be constant; at each ex-date its
step should equal that event's factor. A step with no known event, or a
known event with no step, needs explaining.

## Futures continuous contracts (note only)

Joining successive futures contracts creates jumps at each roll that are
not returns. Common fixes: *difference* back-adjustment (add the roll gap
to earlier prices; preserves point moves but can make old prices negative)
and *ratio* back-adjustment (multiply; preserves percentage returns).
Returns are better computed from each contract's own prices around the
roll. Full treatment is outside this skill.
