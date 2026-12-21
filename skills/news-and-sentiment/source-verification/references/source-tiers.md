# Source tiers for news and event claims

| Field | Value |
|---|---|
| Scope | Ranking sources for market news and recording them |
| Used by | `source-verification` |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Tiers

| Tier | Source | Can confirm on its own? | Cautions |
|---|---|---|---|
| 1 | Primary disclosure: regulatory filing, exchange announcement, official company release | Yes | Check the issuer, date and that it is not superseded |
| 1 | Official data and decisions: statistics agencies, central banks, courts, regulators | Yes | Note release time and later revisions |
| 2 | Established news organisations with editorial standards and a corrections policy, naming their sources | No; corroborates | Even good outlets publish errors; check for corrections |
| 3 | The same, citing anonymous sources | No | Report as "reported, citing people familiar"; status at most *Corroborated* |
| 4 | Aggregators, newsletters, blogs, analyst notes | No | Trace to their origin; often repeat tier 2-3 items |
| 5 | Social media, forums, chat groups | No | Impersonation, manipulation and old items recirculated |

The tier describes the source, not the truth of the claim. A tier-5 post can
be true; it simply cannot raise the status by itself.

## Independence test

Two reports are independent only if each has its own source. Signs they are
not:

- One says "according to [the other outlet]".
- Identical wording or figures appearing minutes apart.
- Both cite "people familiar" with no sign of separate reporting.

## Recording a source

| Field | Example |
|---|---|
| Outlet and author | Name as shown |
| Headline or title | Exact text seen; never reconstructed |
| Publication time | Date, time and time zone as shown; *Unknown* if not shown |
| Updated or corrected time | If shown |
| Sourcing | Named / anonymous / document / none |
| Address | If retrieved |
| Access time | When it was read |

## Common mistakes

- Treating a news article about a filing as the filing.
- Counting syndicated copies as separate sources.
- Using the time the user saw an item as its publication time.
- Treating a deleted post as a retraction (it may simply have been removed).
