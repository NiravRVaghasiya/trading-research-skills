---
name: market-sizing
description: Estimates the size and growth of a market - a precise market definition (product, customer, geography, year, currency, revenue or units), total, serviceable and obtainable market (TAM, SAM, SOM), bottom-up and top-down estimates built from labelled inputs and cross-checked against each other, growth split into volume and price, a low-base-high range with the inputs that matter most, and a check of a company's revenue forecast against the market share it implies. Use when a user asks "how big is the market for X?", "what's the TAM?", "is this growth forecast realistic?", "how much of the market would the company need?" or wants a market estimate for a company, sector or new product. Not for who competes and whether margins last (competitive-positioning), how a company earns its revenue (business-model-analysis), or quoting a paid report's figure without its definition.
license: MIT
metadata:
  version: "0.1.0"
---

# Market Sizing

Produces a **market size estimate**: what exactly is being measured, how big
it is now, how fast it may grow, how far apart the methods are, and what share
a company's plans would require. A market size is a calculation from stated
inputs, not a fact to look up, and different definitions of "the market" can
differ by ten times or more.

**Never broken:** no market size is given without its definition (product,
customer, geography, year, currency, and revenue or units), its method and the
label of every input, and it is always given as a range. A figure from a third
party's report is labelled with its publisher, date and definition, and is
never presented as a measured fact.

## When to use

- "How big is the market for X?", "What's the TAM?"
- Checking whether a company's revenue forecast or a pitch's market claim is
  plausible.
- Before a DCF or thesis that depends on long-run revenue growth.
- Comparing the size and growth of several markets or segments.

## When not to use

- Who competes, market shares already published, and whether margins can last
  → `competitive-positioning`.
- How the company's own revenue, costs and pricing work →
  `business-model-analysis`.
- Forecasting the company's revenue line by line →
  `revenue-earnings-analysis` (this skill supplies the market it must fit in).
- The economy as a whole (GDP, inflation, cycles) → `macro-indicator-analysis`.
- Reproducing a paid report's numbers or text: say that cannot be done; ask
  the user for the figure and its definition instead.

## Inputs

### Required

| Input | Why it is needed | If missing |
|---|---|---|
| What is being sized: product or service, customer type, geography | Defines the market; everything else follows from it | Ask; if the user cannot say, propose two definitions and show both |
| Purpose (screen an idea, check a forecast, support a valuation) | Decides how precise the estimate must be | Assume "check plausibility" and say so |
| Input data (counts, adoption, prices, spending) or permission to look them up | The estimate is built from them | Without either, deliver the input list with what would supply each, and stop |

### Optional

| Input | What it improves |
|---|---|
| Base year and forecast horizon | Default: latest full year; five years |
| A company's revenue and forecast | Implied-share check (workflow step 8) |
| Published market estimates, with publisher, date and definition | Cross-check range |
| Price and volume history | Growth split into volume and price |

### Data requirements and alternatives

- Inputs needed for a bottom-up estimate: number of potential customers,
  share that buy (adoption), units per customer, price per unit, each with a
  source and date. For top-down: a broader measured total (for example
  sector revenue or household spending) and the share that belongs to this
  market.
- **Can browse:** prefer statistical agencies, regulators, company filings
  and industry bodies, in that order; record address and access date. Treat
  consultancy and market-research headline figures as *Estimated* by their
  publisher, and record the definition they used.
- **No browsing:** build only from figures the user supplies or *Assumption*
  inputs stated as such; never quote a market size, population or price from
  memory.
- **No file access:** the user pastes the figures and the excerpts they come
  from; record which document and page.
- **No code execution:** not needed; the estimate is a few multiplications.
  Show each line so the user can rebuild it in a spreadsheet (formulas in
  `references/sizing-methods.md`).

## Workflow

1. **Define the market.** Write one sentence: product, customer, geography,
   year, currency, and whether it counts revenue (what buyers pay), units, or
   something else (for example gross transaction value). State nominal or
   real, and where in the value chain it is measured (manufacturer, retail).
2. **Choose methods** (`references/sizing-methods.md`): bottom-up (customers
   × adoption × units × price) and top-down (a measured total × the share that
   belongs here). Use both when inputs allow; one method alone is reported as
   unchecked.
3. **Build the bottom-up estimate** line by line, every input labelled.
4. **Build the top-down estimate** independently, not by back-solving from
   the bottom-up result.
5. **Triangulate.** Compute the ratio of the larger to the smaller estimate.
   If it exceeds the threshold (Methods), look for the cause (definition,
   double counting, unit mix) before choosing; report both.
6. **Narrow to SAM and SOM.** Apply each restriction (regions served,
   segments, channels) as an explicit factor with its source. SOM is a share
   the company might reach and is always an *Assumption*.
7. **Growth.** Project each driver separately: customer count, adoption,
   units, price. Report the market CAGR and its split into volume and price.
8. **Sanity checks.** Implied share: a company's forecast revenue divided by
   the SAM of the same year. Spending share: the market as a share of
   customers' total budget or of a broader total. Published estimates: show
   their range beside yours, with definitions.
9. **Sensitivity.** Move each main input between a low and a high value one
   at a time; rank inputs by the swing they cause; give low, base and high
   totals.
10. **Report** (Output).

**Stop and ask the user when:** two reasonable market definitions give sizes
more than two times apart and the purpose does not decide between them; the
two methods disagree beyond the threshold and no cause is found; or the only
available figure is a third-party headline with no definition.

## Methods and decision criteria

| Decision | Rule | Default | User can change? |
|---|---|---|---|
| Measure | Revenue at the price buyers pay, in the base year's currency | Revenue, nominal | Yes |
| Methods | Bottom-up and top-down, built independently | Both | Yes, with the result labelled unchecked |
| Agreement threshold | Larger ÷ smaller estimate | Investigate above 2.0 | Yes |
| Reported figure | Range from the two methods; base case only with its reasoning | Range | No |
| Horizon | Growth projected per driver | 5 years | Yes |
| Implied share that needs evidence | Company forecast ÷ SAM in the same year | Above 20%, or above today's leader | Yes |
| Sensitivity | One input at a time, low and high | Each main input | Yes |

| Term | Meaning |
|---|---|
| TAM (total addressable market) | Spending if every potential customer bought, at today's prices |
| Current market | What customers actually spend today |
| SAM (serviceable available market) | The part of the market the company's products, regions and channels can reach |
| SOM (serviceable obtainable market) | The share of SAM the company might realistically win; an *Assumption* |

Say which of TAM and current market a figure is: many published "TAMs" are
full-adoption figures far above today's spending.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark every statement as *Reported fact*, *Reported
  figure* (as published: document, period, publication date, currency,
  units), *Calculated*, *Assumption*, *Forecast* (whose, and dated),
  *Interpretation* or *Unknown*.
- **Double counting:** do not add spending at two stages of one value chain
  (a component and the product containing it).
- **Stock versus flow:** do not mix the installed base (all units in use)
  with annual sales.
- **Unit mix:** keep revenue, gross transaction value and units apart; a
  marketplace's market is its fees, not the value of goods sold.
- **Nominal versus real:** state which; do not compare a nominal growth rate
  with a real one.
- **Circularity:** a company's own market claim is a *Reported figure* from
  an interested party; do not use it to check itself.
- **Optimism:** adoption curves for new products are usually slower than
  forecast; say when the base case assumes fast adoption.
- When sources disagree, report both figures and the gap; never average
  them.

## Output

1. **Summary:** market definition, current size as a range, TAM if
   different, growth rate, and the main uncertainty.
2. **Definition table:** product, customer, geography, year, currency,
   measure, value-chain level.
3. **Bottom-up table:** each input, value, label, source.
4. **Top-down table:** each input, value, label, source.
5. **Triangulation:** both results, the ratio, and the explanation of any gap.
6. **TAM, current market, SAM, SOM** with each restriction factor.
7. **Growth:** drivers, CAGR, volume and price split.
8. **Sensitivity:** inputs ranked by swing; low, base, high.
9. **Checks:** implied share, spending share, published estimates with their
   definitions.
10. **Limitations and open questions.**

## Limitations and failure conditions

- A market size is only as good as its weakest input; with several
  *Assumption* inputs, the range is wide and must be shown as wide.
- New categories have no measured history; both methods then rest on
  assumptions and the result is a scenario, not an estimate.
- Published estimates for the same market often differ by several times
  because definitions differ; without their definitions they cannot be
  compared.
- A large market does not imply the company can win share or earn a profit
  in it.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `competitive-positioning`, `business-model-analysis`,
  `revenue-earnings-analysis`, `dcf-valuation`, `investment-thesis`
- Template: `templates/company-research.md`
