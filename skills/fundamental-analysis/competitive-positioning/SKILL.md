---
name: competitive-positioning
description: Assesses a company's position in its industry and whether its returns can last - market definition and share with sources, industry structure and the five competitive forces, sources of advantage (switching costs, network effects, scale, intangible assets, cost position), evidence from returns, margins and pricing against peers, and threats that could erode the position. Use when a user asks "does this company have a moat?", "who are its competitors?", "can it keep its margins?", "how competitive is the industry?" Not for how the company makes money internally (business-model-analysis), peer valuation (valuation-multiples) or estimating the size of a market (market-sizing).
license: MIT
metadata:
  version: "0.1.3"
---

# Competitive Positioning

Produces a **position assessment**: who the company competes with, what, if
anything, protects its profits, how strong the evidence is, and what could
change it. A claimed advantage counts only if it shows up in the numbers.

**Never broken:** market sizes and shares carry a named source and date, and
company or industry-association estimates are labelled as such. They are never
invented.

## When to use

- Before forecasting margins or returns beyond a few years.
- Judging whether high returns are likely to persist.
- Comparing rivals in one industry.

## When not to use

- How this company's revenue and costs work → `business-model-analysis`.
- Peer valuation → `valuation-multiples`.
- Estimating how big a market is, including a new one → `market-sizing`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Company and the market(s) it competes in | Ask; market definition decides everything else |
| Profitability of the company over at least five years | Ask; advantage is judged from persistence |

### Optional

| Input | What it improves |
|---|---|
| Peers' margins and returns | Relative evidence |
| Market share data with source | Concentration and trend |
| Pricing history, customer retention | Pricing power and switching costs |
| Industry reports, regulatory filings | Structure, entry barriers |

### Data requirements and alternatives

- **Can browse:** prefer regulators, statistical agencies, company filings;
  label consultancy and association estimates.
- **No browsing:** work from supplied material; list what is missing.
- **No file access:** the user pastes market-share figures, segment notes and
  the excerpts relied on; record which pages.
- **No code execution:** not needed; shares and concentration ratios are short
  arithmetic.

## Workflow

1. **Define the market:** product, customer and geography. Note where the
   company's definition is unusually narrow or broad.
2. **Map competitors** and substitutes, with shares if available.
3. **Industry structure:** concentration, growth, capacity, cyclicality.
4. **Five forces** (Methods): rate each as low, medium or high pressure, with
   evidence.
5. **Claimed advantages:** list the company's claims and test each against
   evidence types in Methods.
6. **Evidence from the numbers:** ROIC against cost of capital over the cycle;
   margins against peers; stability of share; price increases without volume
   loss.
7. **Threats:** technology, regulation, new entrants, customer or supplier
   concentration.
8. **Judge** the position and its likely durability, with the strongest
   evidence for and against.

**Stop and ask the user when:** the market cannot be defined without a
judgement that changes the conclusion; show both definitions.

## Methods and decision criteria

**Five forces** (Porter): rivalry among existing firms; threat of new entrants;
threat of substitutes; bargaining power of buyers; bargaining power of
suppliers.

| Source of advantage | Evidence that supports it |
|---|---|
| Switching costs | High retention; price rises absorbed; long contracts |
| Network effects | Value to users rising with users; share gains accelerating |
| Scale | Unit cost falling with volume; leader's margins above followers' |
| Intangible assets (brands, patents, licences) | Price premium with stable volume; protected period stated |
| Cost position | Lower unit cost from location, process or inputs, shown in margins |

| Evidence | Reading (default) |
|---|---|
| ROIC above cost of capital in most years, including a downturn | Some advantage likely |
| High returns only in boom years | Cyclical, not structural |
| Margins converging to peers | Advantage eroding |
| Advantage claimed, no supporting figures | Unproven: *Interpretation* only |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- Survivorship: today's leaders look as if their advantage was obvious.
- Market-size figures vary widely between sources; show the range.
- Do not rank companies on unsourced "moat" labels.

## Output

1. **Position summary** and durability judgement.
2. **Market definition** and competitor map.
3. **Five-forces table** with evidence.
4. **Advantage table:** claim, evidence, verdict.
5. **Relative performance** against peers.
6. **Threats.**
7. **Unknowns and limitations.**

## Limitations and failure conditions

- Advantages are judged after the fact; future threats are hard to see.
- Peer data is often on different definitions.
- Qualitative judgements need explicit evidence to be useful.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `business-model-analysis`, `profitability-efficiency-analysis`,
  `valuation-multiples`, `investment-thesis`, `market-sizing`
- Source: Porter, M. E. "How Competitive Forces Shape Strategy." *Harvard
  Business Review*, 57(2), 137-145 (1979).
