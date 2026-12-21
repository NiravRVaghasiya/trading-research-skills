---
name: event-impact-scenarios
description: Builds scenario analysis for a scheduled or possible event - an economic release, central-bank decision, election, earnings report, regulatory ruling, geopolitical or supply shock - with mutually exclusive scenarios, stated (not invented) probabilities, transmission channels to the affected assets, ranges of impact sized from past analogues or sensitivities with their sample caveats, and the signals that would show which scenario is unfolding. Use when a user asks "what happens to markets if CPI comes in hot?", "how could the election affect this sector?", "what is the downside if the deal is blocked?" or "map the scenarios for this event". Not for forecasting a single outcome, checking whether an event happened (source-verification) or measuring a past event's reaction (earnings-event-research, corporate-event-analysis).
license: MIT
metadata:
  version: "0.1.2"
---

# Event-Impact Scenario Analysis

Produces a **scenario map**: a small set of outcomes that cover the
plausible range, how each would reach prices, a range of possible impact for
each with the evidence behind it, and what to watch. It supports planning
under uncertainty; it does not predict which scenario happens or promise any
outcome.

**Never broken:** probabilities and impact sizes are labelled with their
source: market-implied (with price and time), from a dated published
forecast, from historical analogues (with sample), or the analyst's
judgement (*Estimated*). An unlabelled probability is never shown.

## When to use

- Before a scheduled event (data release, policy meeting, election,
  earnings, court or regulatory date).
- For a possible shock (supply disruption, deal blocked, sanctions).
- Stress-thinking about a position or thesis around an event.

## When not to use

- Did the event happen? → `source-verification`.
- How did a past event move prices? → `earnings-event-research`,
  `corporate-event-analysis`.
- Portfolio-wide stress test → `portfolio-stress-testing`; this skill can
  supply event scenarios to it.

## Inputs

### Required

| Input | If missing |
|---|---|
| The event, its date (or "possible"), and the assets or exposures of interest | Ask |
| Current context: relevant levels and recent data, dated | Ask; else mark scenarios *Context missing* |

### Optional

| Input | What it improves |
|---|---|
| Market-implied pricing (options, rate futures, deal spreads), timestamped | Market probabilities and expected move sizes |
| Consensus or published forecasts, dated | Scenario anchors |
| Past analogous events with reactions | Impact ranges |
| User's positions or exposures | Relevance; size of impact on them |

### Data requirements and alternatives

- **No browsing:** works from supplied context and prices.
- **No market prices:** probabilities must come from dated forecasts or be
  labelled *Estimated*.
- **No code:** a few scenarios with linear sensitivities are manageable by
  hand.
- **No file access:** the user describes the event and pastes exposures and
  prices.

## Workflow

1. **Define the event** precisely: what is decided or released, when, by
   whom, and what the outcome variable is.
2. **Record the baseline:** what is expected and priced now, with sources
   and timestamps.
3. **Choose three to five scenarios** that are mutually exclusive and
   together cover the plausible range, including one tail scenario. Define
   each by observable outcomes (for example "core inflation month-on-month
   0.5% or higher").
4. **Assign probabilities** with their source; they must sum to 100%.
5. **Map transmission channels:** how each scenario reaches each asset
   (rates, earnings, risk appetite, currency, liquidity).
6. **Size impacts as ranges** from market-implied moves, past analogues
   (with sample and dates) or sensitivities (for example duration × rate
   change). Never a single point.
7. **Note asymmetries** (where the market is positioned or priced for one
   side) as *Interpretation*.
8. **List signposts:** early signals of which scenario is unfolding, and
   what would invalidate the map.

**Stop and ask the user when:** the user wants one predicted outcome, or
asks for probabilities with no market, forecast or stated judgement to base
them on.

## Methods and decision criteria

| Source of a probability or size | Label | Caution |
|---|---|---|
| Market-implied (options, futures, spreads) | *Derived*, with price and time | Includes risk premiums |
| Published forecast or survey | *Retrieved*, with source and date | May be stale |
| Historical analogues | *Derived*, with sample and dates | Few, and conditions differ |
| Analyst judgement | *Estimated*, with reasoning | Subjective |

```text
Scenario-weighted impact = Σ probability_i × midpoint impact_i  (shown with each range; never alone)
Linear sensitivity example: bond price change ≈ − duration × yield change
```

| Rule | Default | User can change? |
|---|---|---|
| Number of scenarios | 3-5, one of them a tail | Yes |
| Analogue sample | At least 5 events or labelled *Anecdotal* | Yes |
| Range width | From the spread of analogue outcomes, not a single average | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Separate facts about the event (date, rules, what is known) from scenario
  assumptions.
- Analogues: state the dates and why each is comparable; note what differs
  now (policy, valuations, positioning).
- Avoid causal certainty: "could", "in past cases", not "will".
- Tail scenarios are kept even if uncomfortable or unlikely.
- No position recommendation is drawn from the map without the user's own
  objectives and risk limits.

## Output

1. **Summary:** the event, the baseline and the widest-impact scenario.
2. **Event definition and date.**
3. **Baseline:** expectations and pricing, with sources.
4. **Scenario table:** name, definition, probability (with label),
   channels, impact range per asset (with label).
5. **Asymmetries** (*Interpretation*).
6. **Signposts and invalidation.**
7. **Limitations.**

## Limitations and failure conditions

- Real outcomes can fall outside every scenario.
- Analogues are few and the world changes between them.
- Market-implied probabilities move quickly and include risk premiums.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `macro-indicator-analysis`, `central-bank-policy`,
  `earnings-event-research`, `corporate-event-analysis`,
  `cross-asset-analysis`
