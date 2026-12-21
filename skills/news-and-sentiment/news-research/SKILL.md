---
name: news-research
description: Researches news about a company, sector, market or macro topic and turns it into a dated, sourced event timeline - each item with event time, publication time, source tier, verification status, and facts kept apart from interpretation - then summarises what is new, what is stale, what conflicts and what is still unknown. Use when a user asks "what's the latest on X?", "what happened to this stock today?", "summarise the news on this sector", "why did the market move?" or wants a news brief before analysis. Not for checking one specific claim in depth (source-verification), scoring tone across many items (sentiment-analysis) or the market impact of results (earnings-event-research).
license: MIT
metadata:
  version: "0.1.1"
---

# News Research

Produces a **news brief**: a timeline of relevant items with times, sources
and verification status, a short summary of what is established and what is
not, and open questions. News is the easiest place to present stale,
unverified or invented information as fact, so every item carries its time
and source, and gaps are stated.

**Never broken:** never fabricate a headline, quotation, outlet, link or
timestamp, and never present an item as current or "breaking" without its
publication time. If no news can be retrieved, say so; do not fill the gap
from memory.

## When to use

- A news brief on a company, sector, market or theme.
- "Why did this move today?"
- Preparing context before fundamental, macro or event analysis.

## When not to use

- Deep check of one claim → `source-verification`.
- Tone scoring across many items → `sentiment-analysis`.
- Reaction to earnings → `earnings-event-research`; mergers, buybacks and
  other corporate events → `corporate-event-analysis`.

## Inputs

### Required

| Input | If missing |
|---|---|
| Topic, entity or market | Ask |
| Time window ("last 24 hours", "since 1 March") | Ask; default to the last 7 days and say so |
| News items (supplied or retrieved) | If none can be supplied or retrieved, stop and say so |

### Optional

| Input | What it improves |
|---|---|
| Price data around the window | Matching news with moves (timing only, not cause) |
| The user's purpose (trading context, thesis review) | What to include |
| Preferred or excluded sources | Scope |

### Data requirements and alternatives

- **Browsing available:** start with primary sources (issuer filings,
  official releases), then established outlets; record address and access
  time for each item.
- **No browsing:** work only from items the user pastes or uploads. State
  that the brief covers supplied material only and may miss later news.
- **Assistant knowledge:** may give background on well-established,
  older facts, labelled *Background, not a current source*, never as news.
- **No code execution:** not needed; the work is building a dated, sourced
  timeline.

## Workflow

1. **Fix scope:** entity, aliases and identifiers (ticker, legal name),
   time window, time zone.
2. **Collect items,** primary sources first. Record for each: title as shown,
   outlet, publication time, event time, sourcing, address.
3. **De-duplicate:** group items reporting the same event; keep the earliest
   and any with separate sourcing.
4. **Verify material items** with `source-verification` rules: status for each
   claim that matters to the user's purpose.
5. **Separate fact from interpretation:** what happened (facts, figures,
   statements) versus commentary and analyst opinion.
6. **Flag stale items:** anything first public before the window, or
   recirculated.
7. **Note conflicts and unknowns.**
8. **Match with prices only by timing,** if prices are supplied: say which
   items preceded a move. A move after news is not proof it was caused by
   the news (`event-impact-scenarios` for impact reasoning).
9. **Summarise** what is established, what is reported but unconfirmed, and
   what is unknown.

**Stop and ask the user when:** the entity is ambiguous (several companies
share a name or ticker), or the user wants a cause for a price move with no
items supplied or retrievable.

## Methods and decision criteria

| Decision | Rule (default) | User can change? |
|---|---|---|
| Material item | Could change earnings, cash flows, risk, policy or ownership; or is official | Yes |
| Stale | First public more than 24 hours before the window start, or presented as new when it is not | Yes |
| Include commentary | Only if clearly labelled and relevant to the purpose | Yes |
| Time zone | Convert all times to one stated zone; keep originals | No |

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Every item shows publication time and source; unknown fields are
  *Unknown*.
- Primary disclosure and news report are labelled differently.
- Avoid causal language ("fell because of") unless the cause is confirmed
  and the timing fits; use "after" or "alongside" otherwise.
- Do not repeat unverified claims about named individuals beyond what the
  analysis needs.

## Output

1. **Brief:** three to five sentences: what happened, what is confirmed,
   what is not.
2. **Timeline table:** event time, publication time, item, outlet,
   source tier, status, fact or interpretation.
3. **Conflicts and corrections.**
4. **Stale or recirculated items.**
5. **Price timing,** if prices supplied, without causal claims.
6. **Unknowns and what to watch.**
7. **Coverage note:** sources searched or supplied, window, access time.

## Limitations and failure conditions

- Coverage is limited to what was retrieved or supplied; important news may
  be missing.
- Paywalled or deleted items may be unreadable; record that.
- Early reports in fast-moving events are often wrong; the brief is
  provisional.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `source-verification`, `sentiment-analysis`,
  `corporate-event-analysis`, `earnings-event-research`,
  `event-impact-scenarios`
