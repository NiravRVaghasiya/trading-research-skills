---
name: valuation-multiples
description: Values a company relative to peers and its own history with multiples - P/E, EV/EBITDA, EV/EBIT, EV/sales, price to book, free-cash-flow and dividend yield - building enterprise value correctly, matching numerators with denominators, aligning fiscal periods, choosing and justifying a comparable-company set, and giving an implied value range with what drives the differences. Use when a user asks "is this stock cheap?", "what multiple does it trade on?", "compare it with its peers", wants a comps table or an EV/EBITDA valuation. Not for intrinsic valuation from cash flows (dcf-valuation) or a buy or sell decision (investment-thesis).
license: MIT
metadata:
  version: "0.1.1"
---

# Valuation Multiples and Comparable Companies

Produces a **multiples table and an implied value range**: what the market pays
for this company's earnings, cash flow or assets, compared with similar
companies and with its own past, and why the differences may be justified.

**Never broken:** prices, share counts and forecasts carry their date and
source. Forward multiples use forecasts with a named source; a forecast is never
invented to fill a column.

## When to use

- A quick, market-based view of value.
- A cross-check on a discounted cash-flow valuation.
- Comparing a company with peers or with its own history.

## When not to use

- Value from the company's own cash flows → `dcf-valuation`.
- Peers do not exist in any meaningful sense: say so and rely on
  `dcf-valuation`.
- Banks and insurers: use price to book and earnings with specialist care.

## Inputs

### Required

| Input | If missing |
|---|---|
| Share price with date, diluted shares, latest balance sheet | Stop and ask |
| Earnings, EBITDA or other denominator for a stated period | Ask |

### Optional

| Input | What it improves |
|---|---|
| Peers' figures on the same basis | Comparable-company analysis |
| Forecasts with source and date | Forward multiples |
| History of the company's own multiples | Historical range |
| Growth and return figures for each company | Explains differences |

### Data requirements and alternatives

- The enterprise-value bridge, share-count rules and peer selection are in
  `references/enterprise-value-bridge.md`.
- **Code or spreadsheet / neither:** arithmetic only.
- **No browsing:** prices and peer data must be supplied; mark them *User-provided*
  with their date.
- **No file access:** the user pastes prices, share counts and the figures for
  the company and each peer, with dates.

## Workflow

1. **Market value of equity:** price × diluted shares, same date.
2. **Enterprise value:** bridge from equity value (reference file).
3. **Choose multiples that fit:** EV multiples for comparisons across capital
   structures; equity multiples for financial companies.
4. **Match numerator and denominator** (Methods), and align periods: trailing
   twelve months or the same fiscal year, calendarised if year ends differ.
5. **Select peers** by stated criteria before looking at their multiples.
6. **Build the table:** each company's multiples, growth, margins and returns.
7. **Summarise peers** with the median and range, not the mean alone.
8. **Explain differences** with growth, returns, risk and accounting.
9. **Implied value** at the peer median and quartiles; then per share.
10. **Own history:** current multiple against the company's past range.

**Stop and ask the user when:** fewer than three reasonable peers exist, prices
are stale, or denominators are negative.

## Methods and decision criteria

| Numerator | Denominator must be | Examples |
|---|---|---|
| Enterprise value (all capital) | Before interest: to all providers of capital | EBITDA, EBIT, sales, unlevered free cash flow |
| Equity value (shareholders) | After interest: to shareholders | Net income, levered free cash flow, book equity, dividends |

*Synthetic example:* price 28.00, diluted shares 97 → equity 2,716; net debt 250 →
EV 2,966. EBITDA 209 → EV/EBITDA 14.2×; EPS 1.103 → P/E 25.4×; free-cash-flow yield
1.5%. Four synthetic peers at 9.5×, 11.0×, 12.0× and 13.5× EBITDA (median 11.5×)
imply 17.89 to 26.51 per share, 22.20 at the median.

| Finding | Reading (default) |
|---|---|
| Premium to peers with higher growth and returns | Possibly justified: quantify with `dcf-valuation` |
| Premium without better growth, returns or risk | Market expects something the figures do not show: ask what |
| Discount explained by higher debt or weaker quality | Not necessarily cheap |
| Multiple at the top of its own history | Expectations high relative to the past |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Same definitions across companies: reported or adjusted, lease treatment,
  currency.
- Selection bias: record peers considered and excluded, with reasons.
- Multiples state relative value. A whole sector can be expensive.
- Do not present an implied value as a target price or a recommendation.

## Output

1. **Summary:** current multiples, position against peers and history, main
   reason for the difference.
2. **Equity-to-EV bridge** with dates.
3. **Comparable table:** multiples plus growth, margin, return, leverage.
4. **Peer selection:** included and excluded, with reasons.
5. **Implied value range** per share.
6. **Historical range** of the company's own multiple.
7. **Unknowns and limitations.**

## Limitations and failure conditions

- Market prices can be wrong for whole groups at once.
- Peers are never identical; adjustments are judgements.
- Negative or depressed earnings make multiples misleading.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `dcf-valuation`, `leverage-liquidity-analysis`, `earnings-quality`,
  `investment-thesis`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
