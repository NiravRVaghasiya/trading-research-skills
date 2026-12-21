---
name: revenue-earnings-analysis
description: Explains a company's revenue and earnings growth - organic versus acquired, currency, price, volume and mix, segment contributions, recurring versus one-off items, an earnings-per-share bridge from operations, interest, tax and share count, seasonality, and results against the company's own guidance or a supplied consensus. Use when a user asks "why did revenue grow?", "how much growth was organic?", "what drove EPS?", "did they beat guidance?" or reviews a results release. Not for the statements themselves (financial-statement-analysis), whether earnings are trustworthy (earnings-quality) or the market reaction to results (earnings-event-research).
license: MIT
metadata:
  version: "0.1.3"
---

# Revenue and Earnings Analysis

Produces a **growth bridge**: how much of the change in revenue and earnings per
share came from each source, and which parts are likely to repeat. A headline
growth figure often mixes acquisitions, currency, a one-off gain and fewer
shares.

**Never broken:** consensus estimates, guidance and "beats" are used only from a
cited, dated source. They are never recalled or invented.

## When to use

- Explaining a year's or quarter's results.
- Judging whether growth is organic and repeatable.
- Comparing results with the company's guidance.

## When not to use

- Raw figures still unchecked → `financial-statement-analysis` first.
- "Are these earnings real?" → `earnings-quality`.
- Share-price reaction to results → `earnings-event-research`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Revenue and earnings for the period and its comparison period | Stop and ask |
| Segment, acquisition and currency disclosures | Ask; without them growth cannot be split and is labelled *total only* |

### Optional

| Input | What it improves |
|---|---|
| Volume and price data | Price-volume split |
| Guidance with its date | Comparison with what the company expected |
| Consensus estimate with source and date | Comparison with market expectations |
| Several years of quarterly data | Seasonality, trend |

### Data requirements and alternatives

- **Code or spreadsheet:** build the bridges with formulas.
- **Neither:** the bridges are simple arithmetic and can be done by hand.
- **No browsing:** guidance and consensus only if supplied; otherwise *Unavailable*.
- **No file access:** the user pastes segment and income-statement figures for
  the periods compared.

## Workflow

1. **Match periods:** same length, same season. Quarter compared with the same
   quarter a year earlier unless the business is not seasonal.
2. **Revenue bridge:** organic, acquisitions, disposals, currency (Methods).
3. **Organic split:** price, volume and mix where data exists.
4. **Segments:** each segment's contribution to the change.
5. **Recurring versus one-off:** list items the company or the notes describe
   as non-recurring; check whether similar items appeared in earlier years.
6. **Earnings bridge:** from operating profit to EPS (Methods).
7. **Against guidance and consensus,** if supplied with dates.
8. **Judge repeatability:** which sources of growth can continue and which
   cannot.

**Stop and ask the user when:** acquisitions are large and their contribution
is not disclosed, or a consensus figure is quoted without source or date.

## Methods and decision criteria

```text
Revenue change = organic + acquisitions − disposals + currency effect
Organic growth = (revenue now − acquired revenue − currency effect)
                 ÷ (revenue before − revenue of businesses since sold) − 1
Currency effect ≈ revenue now − revenue now restated at last period's rates
Price-volume (two-factor): volume effect = (Q1 − Q0) × P0;  price effect = (P1 − P0) × Q1

EPS bridge (diluted):
ΔEPS = Δ(operating profit) / shares + Δ(net finance) / shares + Δ(tax) / shares
       + effect of share count change + Δ(minorities and other)
Share count effect = NI_now / shares_now − NI_now / shares_before
```

*Synthetic example:* net income 91 → 107, diluted shares 99 → 97 million. EPS
0.919 → 1.103 (+0.184, +20.0%). Profit at the old share count: (107 − 91) / 99 =
0.162, or 17.6 points. Share count effect: 107/97 − 107/99 = 0.022, or 2.4 points.
Profit growth is the main source here.

| Finding | Reading (default) |
|---|---|
| Organic growth close to reported | Clean growth |
| Most growth from acquisitions | Judge the acquisitions with `capital-allocation` |
| EPS growth well above profit growth | Driven by buybacks or lower tax: ask whether they continue |
| "One-off" items in three of the last five years | Treat them as recurring |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Company "organic" definitions vary: state the company's and your own.
- Adjusted earnings are the company's figure; show the reconciliation to
  reported earnings.
- A guidance comparison uses the guidance in force at the time, not a later
  revision.

## Output

1. **Summary:** growth and its main source in two sentences.
2. **Revenue bridge** with sources.
3. **Price, volume and mix,** if available.
4. **Segment contributions.**
5. **Recurring and one-off items,** with history.
6. **EPS bridge.**
7. **Against guidance and consensus,** with dates, or *Unavailable*.
8. **Repeatability judgement and unknowns.**

## Limitations and failure conditions

- Splits depend on company disclosure and are often approximate.
- Two-factor price-volume splits depend on the order chosen; state it.
- Past growth sources say little about future ones without a reason.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `financial-statement-analysis`, `earnings-quality`,
  `business-model-analysis`, `capital-allocation`, `earnings-event-research`,
  `market-sizing`
