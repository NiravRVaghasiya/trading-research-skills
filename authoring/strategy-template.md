<!--
STRATEGY TEMPLATE
Copy to strategies/<family>/<strategy-id>.md. Replace every <placeholder> and
delete these comments. A strategy is a precise rule set, not a recommendation.
Write rules so two people would code the same signals from them.
-->
# <Strategy name>

| Field | Value |
|---|---|
| ID | <strategy-id> |
| Family | <trend-following / momentum / breakout / mean-reversion / volatility / volume-flow / relative-strength / factor-investing / market-neutral / event-driven> |
| Version | 0.1.0 |
| Status | Defined |
| Last reviewed | <YYYY-MM-DD> |

> **Status meaning.** *Defined*: rules written, not tested. *Under
> research*: testing in progress, see linked evidence. *Rejected*: failed
> validation, kept for the record. No status means "proven". Inclusion in
> this catalogue says nothing about profitability.

## Market hypothesis

<Why this might work: the behaviour or risk premium it tries to capture, and
why it might persist. State what evidence would falsify it.>

## Scope

| Item | Value |
|---|---|
| Asset classes | <e.g. liquid equities, futures> |
| Bar frequency | <e.g. daily close> |
| Typical holding period | <e.g. weeks to months> |
| Universe | <single instrument / defined list and how it is chosen> |

## Required data

| Data | Frequency | Notes |
|---|---|---|
| <e.g. adjusted close> | <daily> | <adjustment, history length, survivorship-free universe> |

## Signal rules

<!-- Only signal logic here. No sizing, no costs. Use exact comparisons and
say which bar's values are used. -->

**Entry (long):** <condition, evaluated on <bar> close>.
**Entry (short):** <condition, or "not used">.
**Exit:** <condition(s)>.
**Signal timing:** Signal is known at <time>; earliest executable time is
<time> (see Execution assumptions).

## Position sizing

<Sizing concept, e.g. fixed fraction, volatility-scaled, equal weight. Give
the formula and units.>

## Portfolio constraints

<Maximum positions, maximum weight per position or sector, gross/net
exposure, leverage, cash rules. "Not applicable" for single-instrument.>

## Risk controls

<Stops, maximum loss rules, volatility filters, kill conditions. State each
as a rule, not a suggestion.>

## Parameters

| Parameter | Meaning | Default | Research range | Notes |
|---|---|---|---|---|
| <name> | <meaning> | <value> | <min-max, step> | <sensitivity concerns> |

## Execution assumptions

| Item | Assumption |
|---|---|
| Order type and timing | <e.g. market order at next session open> |
| Fees | <e.g. X bps per side, configurable> |
| Slippage and spread | <model> |
| Liquidity | <e.g. max % of average daily volume> |
| Rebalancing | <frequency> |

## Expected market regimes

<Where the hypothesis says it should do better and worse, e.g. persistent
trends vs. range-bound markets.>

## Known weaknesses and failure conditions

- <e.g. whipsaw losses in sideways markets>
- <e.g. gap risk through stops>
- <e.g. crowding, regime change, parameter fragility>

## Benchmarks

<At least one: e.g. buy-and-hold of the same instrument; a relevant index;
cash. Explain why each is a fair comparison.>

## Validation requirements

Before Status can move past *Defined*:

- [ ] Data audited (skill `data-quality-audit`).
- [ ] Out-of-sample or walk-forward test with stated split.
- [ ] Costs and slippage included at stated levels, plus a higher-cost case.
- [ ] Parameter sensitivity across the research range.
- [ ] Results compared with the benchmarks.
- [ ] Independent audit of the backtest.

## Example configuration

<A filled-in parameter set, or a short worked example on labelled synthetic
data showing one entry and one exit with the exact values used.>

## Related

- Skills: `<skill-name>`
- References: [<title>](../../references/<domain>/<topic>.md)
