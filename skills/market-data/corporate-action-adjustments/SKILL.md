---
name: corporate-action-adjustments
description: Identifies and handles corporate actions in equity price data - stock splits, reverse splits, cash and special dividends, rights issues, spin-offs, symbol changes, mergers and delistings - explains adjusted versus unadjusted and price-return versus total-return series, checks whether a series is adjusted correctly, and computes adjustment factors from confirmed events with a full audit trail. Use when an audit flags a possible split or jump, when choosing which price series to use for returns, indicators or backtests, or when the user asks what "adjusted close" means or whether their data is adjusted. Not for futures roll adjustment beyond a short note, or for finding corporate-action events the user cannot supply or confirm.
license: MIT
metadata:
  version: "0.1.2"
---

# Corporate-Action Awareness and Adjustment

Produces an **event table** (confirmed and suspected corporate actions), an
**adjustment assessment** (what the series is adjusted for, and whether
correctly) and, when asked, an **adjusted series** with its factors. Using
the wrong series is a common, silent error: unadjusted prices turn a
2-for-1 split into a fake 50% loss, while back-adjusted prices change
historical price levels in ways that break rules based on price.

**Never broken:** no corporate action is invented. Events come from the
user or a cited source; patterns in the data are only *suspected* events.
Original prices are kept alongside adjusted ones.

## When to use

- `data-quality-audit` flagged P2 (possible split or unit change), A1, or A4.
- Choosing a price series for returns, indicators or a backtest.
- The user asks whether data is adjusted, or what adjusted close means.
- Comparing prices from sources that adjust differently.

## When not to use

- Futures continuous contracts: roll adjustment is a different problem
  (see the note in `references/adjustment-methods.md`), not covered in full.
- Finding events with no source: this skill can flag suspected events, but
  confirmation must come from the user, the issuer or a source they accept.
- Fundamental per-share data (EPS, book value per share): adjust with the
  same split factors, but that belongs in fundamental-analysis skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| The price series (close at least; open, high, low, volume if present) | Stop and ask |
| What the series is believed to be (adjusted, unadjusted, unknown) | Record *Unknown* and test it (Workflow step 2) |
| Intended use | Ask; it decides which series is right |

### Optional

| Input | What it improves |
|---|---|
| Corporate-action list: event type, ex-date, ratio or cash amount, currency | Confirms events and allows computing factors |
| Both adjusted and unadjusted series | Implied factors can be checked against events |
| Dividend data | Total-return series |

### Data requirements and alternatives

- **Can run code:** compute factors, adjusted series and checks exactly;
  show the code.
- **No code execution:** for short series or a few events, compute by hand
  with the formulas in `references/adjustment-methods.md` and show each
  step. For long series, give the user spreadsheet steps (factor column,
  cumulative product, multiply) and check sample rows they report.
- **No event list and no browsing:** limit the work to suspected events and
  the assessment; state that adjustments cannot be computed.
- **No file access:** the user pastes the rows around each event (at least
  five either side) and the event list.

## Workflow

1. **Choose the right series for the use** (Methods table) and tell the
   user which one the analysis needs.

2. **Determine the adjustment status of the data.** If both adjusted and
   unadjusted closes exist, compute the ratio adjusted ÷ unadjusted per row
   and find where it steps: steps should match ex-dates. If only one series
   exists, look for split-like jumps (ratio near 1/2, 1/3, 2/3, 1/10, or
   their inverses; check `data-quality-audit` P2): a jump suggests
   unadjusted for that event.

3. **Build the event table**: date (ex-date), type, terms (ratio or cash),
   source, status: *Confirmed* (user or cited source) or *Suspected* (data
   pattern only). Never fill in terms for a suspected event.

4. **Check existing adjustments** against confirmed events: the implied
   factor at each step should equal the factor computed from the event
   (`references/adjustment-methods.md`). Report mismatches, which often
   mean the provider used a different method or missed an event.

5. **Compute an adjusted series** (only if asked and events are
   confirmed): compute each event's factor; multiply all prices before the
   ex-date by the cumulative product of later factors; for splits, divide
   earlier volume by the split's price factor (for a 2-for-1 split, earlier
   volume doubles). Keep original columns, add adjusted columns and a factor column.

6. **Total return** (if asked): compute from unadjusted prices and cash
   dividends; state the reinvestment assumption.

7. **Check the result:** no split-like jumps remain at confirmed events;
   returns on non-event days are unchanged; spot-check one event by hand.

8. **Report** (Output). Flag price-level rules (e.g. "price above 5",
   round-number levels, limit prices) that would be distorted by
   back-adjustment.

**Stop and ask when:** a suspected event would change results and cannot
be confirmed; or events need terms the user has not given (spin-off values,
rights subscription price).

## Methods and decision criteria

| Use | Series to use |
|---|---|
| Returns, volatility, correlations, return-based indicators | Split-and-dividend adjusted, or a total-return series |
| Price-return studies excluding dividends | Split-adjusted only |
| Rules based on actual traded price levels, order prices, historical price filters | Unadjusted prices as they traded, with events handled explicitly |
| Volume analysis across a split | Split-adjusted volume |

Formulas for splits, cash dividends, rights issues and spin-offs, and the
difference between multiplicative adjustment and total return, are in
`references/adjustment-methods.md`.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Labels: events *Confirmed* (with source) or *Suspected*; prices
  *User-provided*/*Retrieved* originals and *Derived* adjusted values.
- Back-adjusted history changes whenever a new event occurs: record the
  date of the last event included.
- Survivorship: delisted securities often disappear from adjusted datasets.
  Note whether the data includes them, and the delisting return if known.
- Do not mix series adjusted by different providers without reconciling
  factors.

## Output

1. **Recommended series for the intended use**, with the reason.
2. **Adjustment status** of the supplied data: Adjusted (for what),
   Unadjusted, Mixed or Unknown, with evidence.
3. **Event table:** ex-date, type, terms, factor, source, status.
4. **Consistency check** of existing adjustments.
5. **Adjusted series and factor column** (if produced), with method and
   last event included.
6. **Distortion warnings** for price-level rules.

## Limitations and failure conditions

- Without a confirmed event list, adjustments cannot be computed, only
  suspected.
- Spin-offs, rights issues and special distributions have several accepted
  adjustment methods; results differ by provider.
- Adjusted series are revised after each new event; analyses must record the
  version used.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `data-quality-audit`, `data-provenance-freshness`,
  `data-normalization`
