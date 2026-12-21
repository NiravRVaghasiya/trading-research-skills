---
name: corporate-event-analysis
description: Analyses non-earnings corporate events - mergers and acquisitions, tender offers, spin-offs, share buybacks and issuance, dividend changes, management and board changes, index additions and deletions, rating changes, litigation and regulatory decisions, activist stakes - by confirming the event in primary disclosures, recording the terms and timeline, the conditions that must be met, the deal spread and implied completion odds for pending deals, and the price reaction against the market. Use when a user asks "what does this acquisition mean?", "what is the merger spread?", "will the deal close?", "how did the stock react to the CEO leaving?" or "what happens at the index change?". Not for earnings announcements (earnings-event-research), adjusting price history for splits and dividends (corporate-action-adjustments) or judging management's long-run capital allocation (capital-allocation).
license: MIT
metadata:
  version: "0.1.1"
---

# Corporate-Event Analysis

Produces an **event file**: what was announced (from the primary source),
its terms and timeline, the conditions and risks still open, the market's
reaction and, for pending deals, what the price implies about completion.
Corporate events are often reported first as rumours and change terms
before they complete, so the file tracks status over time.

**Never broken:** event terms (prices, ratios, dates, conditions) come from
the primary announcement or filing. Reports and rumours are recorded as
such, with their verification status, never as agreed terms.

## When to use

- A merger, acquisition, tender offer or spin-off is announced or rumoured.
- Buyback, issuance or dividend change.
- Leadership change, activist stake, index change, rating change,
  litigation or regulatory decision.

## When not to use

- Earnings releases → `earnings-event-research`.
- Adjusting a price series for a completed split, dividend or spin-off →
  `corporate-action-adjustments`.
- Whether management allocates capital well over years →
  `capital-allocation`.

## Inputs

### Required

| Input | If missing |
|---|---|
| The company and the event | Ask |
| Primary announcement or filing, or the report to be verified | If neither is available, stop; the event cannot be analysed |

### Optional

| Input | What it improves |
|---|---|
| Prices of the companies involved and the market | Reaction, deal spread |
| Deal documents (conditions, break fees, timetable) | Completion risk |
| Earlier events of the same type | Base rates (labelled with sample) |

### Data requirements and alternatives

- **Browsing available:** search the issuer's regulatory filings and
  official releases first; then established outlets.
- **No browsing:** analyse the supplied documents only; state that later
  amendments may exist.
- **No code:** spread and reaction arithmetic is short and can be done by
  hand.
- **No file access:** the user pastes the announcement text and dated prices.

## Workflow

1. **Verify the event** with `source-verification` rules; record status
   (*Confirmed*, *Reported*, *Rumoured*).
2. **Classify it** (Methods) and record announcement time, effective dates
   and the parties.
3. **Record the terms** from the primary source: price, cash or shares,
   exchange ratio, size, dates, conditions, break fees.
4. **Build the timeline:** announcement, approvals needed (shareholders,
   regulators, financing), expected completion, deadlines.
5. **Measure the reaction:** abnormal return of each party from day 0 (first
   session able to trade on it), market model as in
   `earnings-event-research`, or market-adjusted for a quick view.
6. **For pending deals,** compute the deal spread and implied completion
   probability (Methods), with the fallback price labelled *Estimated*.
7. **List open risks:** regulatory, financing, votes, competing bids,
   litigation, material adverse change clauses.
8. **Record what would change the reading,** and update the file as status
   changes.

**Stop and ask the user when:** terms differ between sources, or the user
wants a completion probability presented as fact.

## Methods and decision criteria

| Event type | Primary source to find | Key fields |
|---|---|---|
| Merger or acquisition | Merger agreement, announcement, offer document | Consideration, ratio, conditions, break fee, outside date |
| Tender offer | Offer document | Price, minimum acceptance, expiry |
| Spin-off | Separation documents | Ratio, record and distribution dates |
| Buyback or issuance | Board authorisation, filing | Size, method, period, dilution |
| Dividend change | Board declaration | Amount, dates |
| Leadership change | Company release, filing | Who, effective date, reason given |
| Index change | Index provider announcement | Effective date, weight |
| Rating change | Rating agency release | Old and new rating, outlook |
| Litigation or regulation | Court or regulator record | Decision, amount, appeal route |

```text
Cash deal spread  = offer price ÷ target price − 1
Share deal spread = (exchange ratio × acquirer price) ÷ target price − 1
Annualised spread ≈ spread × 365 ÷ days to expected completion
Implied completion probability ≈ (target price − fallback) ÷ (offer value − fallback)
```

*Synthetic:* cash offer 50.00, target trades at 47.00, fallback price if the
deal fails estimated at 38.00. Spread = 6.4%. Implied probability ≈ (47 − 38) ÷
(50 − 38) = 75%. The answer depends heavily on the fallback estimate; show
a range.

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Rumoured terms are never used as agreed terms.
- Implied probabilities ignore time value, financing costs and risk premium;
  label them *Estimated*.
- Base rates from earlier deals need the sample, period and selection
  stated.
- A reason given for a leadership change is the company's statement, not
  verified fact.
- Index events: price moves before the effective date can reverse; note
  the announcement and effective dates separately.

## Output

1. **Summary:** event, status, key terms, main open risk.
2. **Verification:** status and primary source.
3. **Terms table** with source.
4. **Timeline** and conditions.
5. **Reaction:** abnormal returns by party and window.
6. **Deal spread and implied probability,** if pending, with range.
7. **Open risks and triggers.**
8. **Limitations.**

## Limitations and failure conditions

- Deal outcomes depend on decisions (regulators, courts, votes) that are
  hard to predict.
- Fallback prices are guesses; implied odds inherit their error.
- Event reactions mix the event with same-day market and sector news.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `source-verification`, `earnings-event-research`,
  `corporate-action-adjustments`, `capital-allocation`,
  `management-governance`, `event-impact-scenarios`
