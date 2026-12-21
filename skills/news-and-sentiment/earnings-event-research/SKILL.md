---
name: earnings-event-research
description: Researches company earnings announcements as market events - announcement timing (before the open or after the close) and the correct first trading day, earnings and revenue surprise against a dated consensus, guidance changes, the options-implied move versus the actual move, abnormal returns over a defined event window from a stated market model, and post-announcement drift - and keeps reported facts, consensus figures and interpretation apart. Use when a user asks "how did the stock react to earnings?", "was the move bigger than expected?", "what is the implied move?", "did the beat matter?" or studies earnings reactions across many announcements. Not for analysing the results themselves (revenue-earnings-analysis), whether earnings are trustworthy (earnings-quality) or other corporate events (corporate-event-analysis).
license: MIT
metadata:
  version: "0.1.1"
---

# Earnings-Event Research

Produces an **earnings-event record**: when results were released, what was
expected (from a dated source), what was reported and guided, how the share
price moved against the market and against the options-implied move, and how
confident that reading is. The share-price reaction mixes the results, the
guidance, the call and the market, so the record separates them as far as
evidence allows.

**Never broken:** consensus estimates, implied moves and reported figures are
used only from a cited, dated source. Never recall or invent a consensus
figure, and never place the event on the wrong trading day: results released
after the close move the price on the **next** session.

## When to use

- Reviewing one company's reaction to its results.
- Before results: what move the options market implies.
- Studying reactions across many announcements (event study).

## When not to use

- Why revenue and EPS changed → `revenue-earnings-analysis`.
- Whether earnings are high-quality → `earnings-quality`.
- Mergers, buybacks, management changes, index changes →
  `corporate-event-analysis`.
- A trading strategy around earnings → the `post-earnings-drift` strategy
  definition and validation skills.

## Inputs

### Required

| Input | If missing |
|---|---|
| Company, fiscal period and announcement date **and time** (with time zone) | Ask; without the time, mark day 0 as *Uncertain* and show both possible days |
| Daily prices for the stock and a market index around the event | Stop and ask |

### Optional

| Input | What it improves |
|---|---|
| Reported figures (EPS, revenue, guidance) from the release | Surprise and guidance change |
| Consensus with provider and as-of date | Surprise |
| Options prices before the event | Implied move |
| Many past announcements | Typical reaction, drift |

### Data requirements and alternatives

- **No browsing:** works from supplied release text, prices and consensus.
  Company releases and filings are the primary sources if browsing is
  available.
- **No consensus:** report guidance change and price reaction only; the
  surprise is *Unavailable*.
- **No code:** a single event's returns can be computed by hand; an event
  study across many events needs a spreadsheet or code.
- **No file access:** the user pastes release excerpts, consensus figures and
  dated prices.

## Workflow

1. **Fix the event time:** announcement date, time and time zone; define day 0
   as the first session that could trade on the news.
2. **Record reported facts** from the primary release: figures, guidance, any
   restatement. Quote only text seen.
3. **Measure the surprise** against the dated consensus: absolute, percentage
   and standardised (`references/event-study-method.md`).
4. **Record guidance change** against the company's previous guidance.
5. **Compute the reaction:** raw and abnormal return for day 0 and a short
   window (for example day −1 to day +1), using a market model estimated
   before the event.
6. **Compare with the implied move** if options data exists.
7. **Check post-announcement behaviour** over a stated window, labelled
   descriptive for one event.
8. **For many events,** run the event study in the reference: average and
   cumulative abnormal returns, with t-statistics and sample size.
9. **Interpret** with care: name competing explanations (guidance, margins,
   market move, sector news the same day).

**Stop and ask the user when:** the announcement time is unknown and both
days moved, or consensus figures come without a provider or date.

## Methods and decision criteria

```text
Surprise % = (actual − consensus) ÷ |consensus|
Abnormal return AR_t = R_t − (α + β × R_market,t)     (α, β from days −250 to −30)
CAR[a, b] = Σ AR_t for t = a..b
Implied move ≈ price of the at-the-money straddle expiring just after the event ÷ share price
```

| Reading | Rule (default) | User can change? |
|---|---|---|
| Large reaction | |AR day 0| > 2 × standard deviation of daily AR in the estimation window | Yes |
| Moved more than implied | |actual move| > implied move | Yes |
| Guidance-driven | Reaction sign matches guidance change but not the EPS surprise | Yes |
| Drift claim | Only from many events, with an out-of-sample test | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- **Evidence types.** Mark statements as *Reported fact*, *Consensus (provider,
  date)*, *Calculated*, or *Interpretation*.
- Use adjusted prices for returns across a split or dividend.
- Consensus differs by provider and changes until the release; record which
  and when.
- Company "adjusted EPS" and the consensus definition must match.
- Many-event studies: point-in-time universe, delisted firms included,
  overlapping events handled, multiple tests counted.

## Output

1. **Summary:** reaction, main reason in evidence, confidence.
2. **Event timing:** date, time, day 0.
3. **Reported facts and guidance** with source.
4. **Surprise table:** consensus (provider, date), actual, surprise.
5. **Reaction table:** raw and abnormal returns by window; implied move.
6. **Competing explanations.**
7. **Many-event results,** if applicable, with sample and statistics.
8. **Limitations.**

## Limitations and failure conditions

- One event is an anecdote; its abnormal return has wide uncertainty.
- Implied moves include the whole time to expiry, not only the event.
- Pre-release information leaks, guidance changes and same-day market news
  make attribution uncertain.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `revenue-earnings-analysis`, `earnings-quality`,
  `corporate-event-analysis`, `source-verification`,
  `corporate-action-adjustments`
- Strategy: `strategies/event-driven/post-earnings-drift.md`
