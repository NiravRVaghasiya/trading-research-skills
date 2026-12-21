---
name: business-cycle-analysis
description: Places an economy in its business cycle - expansion, slowdown, contraction or recovery - by combining growth, labour, inflation, credit, yield-curve and survey evidence into a dated, point-in-time cycle assessment, with leading, coincident and lagging indicators kept apart and recession rules of thumb treated as fallible. Use when a user asks "are we heading into a recession?", "what stage of the cycle are we in?", "is this a soft landing?" or wants cycle phases for historical research. Not for reading one release (macro-indicator-analysis), naming the market's own regime (market-regime-analysis) or timing trades from the cycle.
license: MIT
metadata:
  version: "0.1.2"
---

# Business-Cycle Analysis

Produces a **cycle assessment**: the most likely current phase, the evidence
for and against it, the probability language that evidence supports, and
the signals that would change it. Official recession dates are set long after
the fact, so a real-time assessment is always a judgement from incomplete,
revised data.

**Never broken:** official cycle dates (for example from the US National
Bureau of Economic Research, NBER) are announced months, sometimes more than
a year, after the turning point. In any historical study, a phase label is
used only from the date it could have been known.

## When to use

- "Is a recession coming?"
- "Where are we in the cycle?"
- Labelling cycle phases for historical research, with honest timing.

## When not to use

- One release → `macro-indicator-analysis`.
- Market behaviour regimes (volatility, trend, correlation) →
  `market-regime-analysis`.
- Allocating a portfolio by cycle phase → `portfolio-construction`;
  this skill supplies the assessment only.

## Inputs

### Required

| Input | If missing |
|---|---|
| Country or region | Ask |
| Recent data on output, labour market and at least one leading indicator, with release dates | Stop and ask; a cycle view from one series is not offered |

### Optional

| Input | What it improves |
|---|---|
| Yield-curve slope | Leading evidence (`rates-yield-curve`) |
| Credit conditions | Leading evidence (`credit-liquidity-conditions`) |
| Business and consumer surveys | Timely breadth |
| Inflation and policy stance | Distinguishes soft landing from stagflation risk |
| Historical cycle dates with announcement dates | Honest historical labelling |

### Data requirements and alternatives

- **No browsing:** works from supplied data; statistics agencies, central
  banks and cycle-dating bodies are optional sources.
- **No code:** a scoring table of a dozen signals is manageable by hand.
- **Thin data:** say which indicator groups are missing and lower the
  confidence accordingly.
- **No file access:** the user pastes the latest readings with their release
  dates, one short table per indicator.

## Workflow

1. **Collect evidence by role** (Methods table): leading, coincident,
   lagging. Record release date and vintage for each.
2. **Read each indicator** with `macro-indicator-analysis` rules: trend, not
   one month.
3. **Score each indicator:** improving, stable or deteriorating, with the
   rule used.
4. **Weigh coincident evidence first** for "where are we now"; leading
   evidence for "where are we going".
5. **Check rules of thumb** (curve inversion, unemployment rule, survey
   thresholds) and record their known false signals and lead times.
6. **Choose the phase** (Methods) and state confidence in words, with the
   count of signals each way.
7. **Name the alternative** phase and what evidence would make it the
   better reading.
8. **For historical labelling,** apply the phase only from the date the
   evidence was released, or from the announcement date of official dates.

**Stop and ask the user when:** the user wants a recession probability as a
precise number without a stated model, or wants hindsight cycle dates used in
a backtest.

## Methods and decision criteria

| Role | Typical indicators |
|---|---|
| Leading | Yield-curve slope, building permits, new orders, credit spreads and lending standards, initial jobless claims, equity prices, business-survey expectations |
| Coincident | Payroll employment, industrial production, real income excluding transfers, real sales |
| Lagging | Unemployment duration, core services inflation, unit labour costs, loan delinquencies |

| Phase | Coincident evidence | Leading evidence |
|---|---|---|
| Expansion | Growing at or above trend | Stable or improving |
| Slowdown | Growing below trend | Deteriorating |
| Contraction | Falling across most measures | Deteriorating or stabilising |
| Recovery | Turning up from a low | Improving |

Confidence language (default): **likely** when at least two-thirds of
available signals agree; **possible** when about half agree; **unclear**
otherwise. Never convert this into a percentage without a stated model.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Point-in-time: use first releases or the vintage available at the date
  (see `macro-indicator-analysis`, reference `release-vintages.md`).
- Recession rules of thumb were fitted on few episodes; report their
  failures alongside their successes.
- A published model probability is *Estimated*, attributed and dated.
- Do not count the same information twice (for example several
  manufacturing surveys as independent signals).

## Output

1. **Assessment:** phase, confidence, signal count.
2. **Evidence table:** indicator, role, latest reading, release date,
   direction.
3. **Rules of thumb:** status and known reliability.
4. **Alternative reading** and what would confirm it.
5. **Watch list** of upcoming releases.
6. **Limitations.**

## Limitations and failure conditions

- Revisions can turn a "slowdown" into a "contraction" months later.
- Each cycle differs; shocks (pandemics, wars, energy crises) break the
  usual sequence of indicators.
- The cycle phase says little about the timing of market turning points.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `macro-indicator-analysis`, `rates-yield-curve`,
  `credit-liquidity-conditions`, `market-regime-analysis`
