---
name: business-model-analysis
description: Explains how a company makes money and what drives its profits - revenue model, customers and pricing, volume and price drivers, unit economics, fixed and variable costs, operating leverage, capital and working-capital needs, cyclicality and key dependencies - using disclosed segment data and stating where evidence is thin. Use when a user asks "how does this company make money?", "what drives its profits?", "is this a good business?", "how cyclical is it?" or needs business quality assessed. Not for industry structure and rivals (competitive-positioning), the reported numbers themselves (financial-statement-analysis) or valuation.
license: MIT
metadata:
  version: "0.1.0"
---

# Business Model Analysis

Produces a **business model map**: who pays, for what, how often, what it costs
to serve them, and how profit responds when volume or price changes. It turns
the company's description of itself into testable statements.

**Never broken:** unit economics (customer acquisition cost, lifetime value,
retention) are reported only when the company discloses their inputs. They are
never reconstructed from guesses and presented as facts.

## When to use

- After the profile, before modelling or valuation.
- "Why are margins rising?" or "what happens in a downturn?"
- Comparing two companies that look similar but earn differently.

## When not to use

- Who the rivals are and whether returns can last → `competitive-positioning`.
- Ratio calculations → `profitability-efficiency-analysis`.
- Revenue growth decomposition → `revenue-earnings-analysis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Annual report narrative and segment disclosures | Ask; without them the map is generic and labelled so |
| Income statement for at least three years | Ask; cost behaviour cannot be judged from one year |

### Optional

| Input | What it improves |
|---|---|
| Operating data: volumes, prices, customers, subscribers, units | Separates price from volume |
| Investor presentations | Management's own description of drivers, marked as such |
| A downturn year in the history | Evidence of operating leverage |

### Data requirements and alternatives

- **Can run code or a spreadsheet:** regress costs on revenue (Methods).
- **Neither:** compare changes between two years by hand.
- **No browsing / no file access:** work from what the user supplies; list the
  documents that would complete the picture.

## Workflow

1. **Revenue model:** product sale, recurring subscription, usage-based,
   licence, commission, interest spread, or a mix. Share of each where
   disclosed.
2. **Customers:** types, concentration, contract length, switching cost as
   described, renewal or retention data if disclosed.
3. **Drivers:** write revenue as a product of measurable parts, for example
   units × price, or customers × revenue per customer. Mark which parts are
   disclosed.
4. **Cost structure:** split costs into mostly variable and mostly fixed, from
   the notes and from how costs moved with revenue.
5. **Operating leverage** (Methods).
6. **Capital needs:** capital expenditure, working capital and acquisitions as a
   share of revenue; what must be spent to grow.
7. **Cyclicality and dependencies:** link to economic cycles, commodity inputs,
   key suppliers, regulation, licences, a few large customers.
8. **Write the model in testable statements,** each with its evidence and what
   would contradict it.

**Stop and ask the user when:** the company's segments mix very different
businesses and no breakdown is available, or the history contains a major
acquisition that hides the underlying trend.

## Methods and decision criteria

```text
Degree of operating leverage (DOL) = % change in operating profit ÷ % change in revenue
Fixed-cost estimate: regress operating costs on revenue across years;
  slope ≈ variable cost per unit of revenue, intercept ≈ fixed costs (rough, few points)
Capital intensity = capital expenditure ÷ revenue
Working-capital intensity = (receivables + inventory − payables) ÷ revenue
```

*Synthetic example:* revenue rises from 880 to 990 (+12.5%) and operating profit
from 140 to 161 (+15.0%): DOL = 1.2. A small value: costs largely move with
revenue. The same leverage works in reverse in a downturn.

| Feature | Usually a stronger model | Usually a weaker model |
|---|---|---|
| Revenue | Recurring, contracted, diversified | One-off, project-based, concentrated |
| Pricing | Raised without visible volume loss | Set by commodity or tender |
| Costs | Mostly variable, or fixed but spread over growing volume | Fixed and high with volatile volume |
| Capital | Little needed to grow | Heavy capital or working capital per unit of growth |

These are tendencies. State the evidence for each cell used.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Management's description of its strengths is *Interpretation* by an
  interested party until supported by figures.
- Regression on three to five years is illustrative; say so.
- Acquisitions, disposals and currency changes distort cost behaviour: adjust or
  flag.

## Output

1. **One-paragraph model:** who pays, for what, how profit is made.
2. **Revenue model and driver tree,** disclosed parts marked.
3. **Cost structure** and operating leverage.
4. **Capital and working-capital needs.**
5. **Cyclicality and dependencies.**
6. **Testable statements** with evidence and what would contradict each.
7. **Unknowns.**

## Limitations and failure conditions

- Disclosure decides how deep this can go; many companies publish no unit data.
- Past cost behaviour may not hold at a different scale.
- A good model can still be a poor investment at the wrong price.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `company-overview`, `competitive-positioning`,
  `profitability-efficiency-analysis`, `revenue-earnings-analysis`
- Worked example: `examples/company-research/synthetic-company-valuation.md`
