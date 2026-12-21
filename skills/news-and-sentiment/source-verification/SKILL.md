---
name: source-verification
description: Verifies a market-relevant claim, headline or rumour - traces it to its original source, ranks source quality (primary disclosure, official data, reputable report, aggregator, social media), checks publication and event timestamps, tests whether corroborating reports are truly independent, records conflicting reports, and gives a verification status (confirmed, corroborated, single-source, disputed, unverified, false). Use when a user asks "is this true?", "where did this headline come from?", "has the company confirmed it?", "is this old news?" or before any analysis relies on a news item. Not for collecting all news on a topic (news-research), scoring tone (sentiment-analysis) or checking the provenance of a price file (data-provenance-freshness).
license: MIT
metadata:
  version: "0.1.2"
---

# Source Verification

Produces a **verification record** for each claim: what exactly is claimed,
who first said it and when, whether a primary source confirms it, how many
independent sources support or dispute it, and the resulting status. Markets
react to unverified reports, and many repeated stories trace back to one
origin.

**Never broken:** a claim's status is never raised beyond what the evidence
shows. A news report about a filing is not the filing; ten articles quoting
one anonymous source are one source.

## When to use

- Before relying on any headline, rumour or social-media post.
- When reports conflict.
- When a "breaking" item may be old.
- As the checking step inside `news-research`, `earnings-event-research` and
  `corporate-event-analysis`.

## When not to use

- Building a full timeline of news on a topic → `news-research`.
- Measuring tone across many items → `sentiment-analysis`.
- Checking where a dataset came from → `data-provenance-freshness`.

## Inputs

### Required

| Input | If missing |
|---|---|
| The claim, in the exact words of the item being checked | Ask; paraphrases lose detail |
| Where the user saw it, and when | Ask; else *Unknown* |

### Optional

| Input | What it improves |
|---|---|
| Links, screenshots or text of the original item | Tracing the origin |
| The primary document (filing, official release) | Confirmation |
| Other reports, with timestamps | Corroboration or conflict |

### Data requirements and alternatives

- **Browsing available:** search the issuer's regulatory filings and
  official channels first, then reputable outlets
  (`references/source-tiers.md`). Record each address and access time.
- **No browsing:** verify only against material the user supplies. The best
  possible status without a primary source is *Corroborated*, and usually
  *Single-source* or *Unverified*. Tell the user which primary source would
  settle it.
- Never treat the assistant's own background knowledge as a source for a
  recent event.
- **No file access:** the user pastes the claim, its source text and any
  documents to check it against.
- **No code execution:** not needed; verification is reading and tracing.

## Workflow

1. **Restate the claim** precisely: who, what, when, how much. Split
   compound claims into separate ones.
2. **Find the origin:** the earliest item that makes the claim. Record
   outlet, author, publication time with time zone, and whether it cites
   named, anonymous or no sources.
3. **Look for a primary source:** regulatory filing, official statement,
   court record, official statistics. Record its time.
4. **Check independence** of other reports: do they cite the origin, each
   other, or separate sources?
5. **Check timing:** event time versus first publication time versus when the
   user saw it. Flag anything presented as new that was public earlier.
6. **Record conflicts:** denials, different figures, corrections, retractions.
7. **Assign status** (Methods) and state what would change it.

**Stop and ask the user when:** the claim cannot be stated precisely, or the
user wants to act on a claim that is *Unverified* or *Disputed*.

## Methods and decision criteria

| Status | Rule |
|---|---|
| Confirmed | A primary source states it |
| Corroborated | At least two **independent** reputable sources report it; no primary source yet |
| Single-source | One reputable source, or several repeating one origin |
| Disputed | Credible sources conflict, or the subject denies it |
| Unverified | Origin unknown, anonymous social media, or no reputable source |
| False | A primary source contradicts it, or the origin retracted it |
| Stale | True, but public earlier than presented; give the first public time |

*Stale* can combine with any other status (for example *Confirmed, Stale*).

## Quality and risk controls

- **Data labels.** Label every figure: *User-provided*, *Retrieved* (source
  and access date), *Derived* (inputs and method shown), *Estimated*
  (reasoning shown), *Stale* (as-of date given), *Synthetic*, or
  *Unavailable*.
- Never invent a headline, quotation, outlet, author, link or timestamp. A
  missing field is *Unknown*.
- Quote only text actually seen; mark paraphrase as paraphrase.
- Screenshots and images can be altered or taken out of context; they do not
  raise status on their own.
- Watch for impersonation: look-alike account names and domains.
- A correction or retraction outranks the original report.

## Output

For each claim:

1. **Claim** as stated.
2. **Status** and one-line reason.
3. **Origin:** outlet, author, time, sourcing.
4. **Primary source:** document and time, or *None found*.
5. **Independent corroboration** and **conflicts**.
6. **Timing:** event time, first publication, when seen; staleness.
7. **What would change the status.**

## Limitations and failure conditions

- Without browsing, verification is limited to supplied material; say so.
- Fast-moving events can change status within minutes.
- Some primary sources are not public; *Corroborated* may be the best
  available status for a long time.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `news-research`, `corporate-event-analysis`,
  `earnings-event-research`, `data-provenance-freshness`,
  `evidence-ledger`
