---
name: data-provenance-freshness
description: Records where market data came from and how current it is - source and source type, retrieval method and time, as-of time, publication delay, adjustment basis, revisions or vintage, licence or usage terms, and transformations since retrieval - and judges whether the data is fresh enough for the intended use. Produces a provenance record and a freshness verdict. Use when starting research with any dataset, before reporting results that depend on current prices, when sources disagree, or when the user asks "how old is this data?" or "where is this from?". Not for checking values for errors (data-quality-audit) or for obtaining data.
license: MIT
metadata:
  version: "0.1.1"
---

# Data Provenance and Freshness

Produces a **provenance record** (what the data is, where it came from, what
has been done to it) and a **freshness verdict** (whether it is current
enough for the purpose). Research is only as credible as its data, and a
reader cannot judge data whose origin and age are unknown. Stale data
presented as current is one of the most damaging errors in market research.

This bundle supplies no data and cannot make data real-time.

**Never broken:** never present data as more current, more official or
better sourced than the evidence shows. Unknown is recorded as Unknown.

## When to use

- At the start of any research using a dataset.
- Before a report that states or depends on "current" prices or levels.
- When two sources disagree.
- When results must be reproducible later.

## When not to use

- Checking whether values are internally consistent → `data-quality-audit`.
- Getting data. If the host can browse and the user agrees, optional public
  sources (exchange, regulator or central-bank sites) may be used, but this
  skill does not require any account or key.

## Inputs

### Required

| Input | If missing |
|---|---|
| The dataset or its profile | Stop and ask |
| Intended use and the decision time it supports (e.g. "today's close", "historical study to 2024") | Ask; freshness cannot be judged without it |

### Optional

| Input | What it improves |
|---|---|
| Source name and how the data was obtained | Source assessment |
| Download or retrieval time | Age and reproducibility |
| Provider documentation (delay, adjustment method, revision policy, terms) | Replaces assumptions with facts |
| Earlier downloads of the same data | Detects revisions |

### Data requirements and alternatives

- Works from what the user knows and what the file shows. When the user
  does not know a field, record *Unknown* and state its consequence.
- **Can browse (optional):** provider documentation may confirm delay,
  adjustment or terms. Cite the page and access date. Do not browse without
  the user's agreement when it would send their data anywhere.
- **Can run code (optional):** compute a checksum (e.g. SHA-256) of the file
  so later readers can confirm they have the same file.
- **No file access:** the user describes where the data came from and pastes
  any header or provider notice.
- **No code execution:** not needed except for the optional checksum; record
  the file name, size and row count instead.

## Workflow

1. **Identify the source and its type.** Primary (exchange, issuer,
   regulator, central bank), data vendor, aggregator or free website,
   broker platform, the user's own records, or unknown. Note whether the
   source itself is the originator or redistributes others' data.

2. **Record retrieval.** Method (download, export, copy-paste, API by the
   user), retrieval time with timezone, who retrieved it, file name, and
   checksum if available.

3. **Record timing properties.**
   - **As-of time:** the time of the latest value in the data.
   - **Delay:** real-time, delayed (by how much), end-of-day, or unknown.
     Many free sources are delayed; never assume real-time.
   - **Availability time:** when each value could actually have been known
     (e.g. a daily close is known after the close; a revised series value
     only after its revision). Matters for backtests: see
     `timestamp-integrity`.

4. **Record content properties.** Adjustment basis (none, splits, splits and
   dividends, unknown), currency and units, identifier type, coverage
   (which symbols, which period), and survivorship (does the universe
   include instruments that no longer trade?).

5. **Record revisions and vintage.** Can the provider change history? Is
   this a first release or a revised vintage? Compare overlapping
   downloads if available and record differences.

6. **Record terms.** Any licence or usage terms the user knows of, especially
   limits on redistribution. If unknown, say so and avoid redistributing
   the data in shared outputs.

7. **Record transformations** since retrieval, or point to the
   transformation log from `data-normalization`.

8. **Judge freshness** against the intended use (Methods).

9. **Write the record and verdict** (Output).

**Stop and ask when:** the intended use requires current data and the
retrieval time or as-of time is unknown.

## Methods and decision criteria

**Age** = analysis time − as-of time, stated in trading sessions as well as
calendar time (a Monday analysis of Friday's close is one session old).

| Freshness verdict | When |
|---|---|
| Current for use | Age is within what the use needs (e.g. latest completed session for a daily review) |
| Stale for use | Older than the use needs. Label affected values *Stale* with their as-of time, and say what changes if newer data were used |
| Not applicable | Historical research with a fixed end date; record the end date instead |
| Unknown | As-of or retrieval time unknown and the use depends on it |

**Source reliability** is described, not scored: originator or
redistributor; documented methodology or not; known revision practice;
agreement with a second source where checked.

## Quality and risk controls

- Every value used in a report carries its as-of time if it could be
  mistaken for current.
- When sources conflict, report both with provenance; do not average them
  or pick one silently.
- Never describe delayed or end-of-day data as "live" or "real-time".
- Data labels: *User-provided*, *Retrieved* (source, access date),
  *Derived*, *Estimated*, *Stale*, *Synthetic*, *Unavailable*.

## Output

1. **Provenance record** (table): source, source type, originator or
   redistributor, retrieval method, retrieval time, checksum, as-of time,
   delay, adjustment basis, currency and units, identifier type, coverage,
   survivorship, revision status, terms, transformations. Unknowns shown as
   *Unknown*.
2. **Freshness verdict** for the stated use, with age in sessions and
   calendar time.
3. **Consequences:** how unknowns or staleness limit the research.
4. **Questions for the user.**

## Limitations and failure conditions

- Provenance is only as good as what the user and the file reveal; the
  assistant cannot verify an unnamed source.
- A trustworthy source can still deliver wrong values; provenance does not
  replace `data-quality-audit`.
- Usage terms cannot be confirmed from data alone.

## Related

Optional further reading in the full repository. This skill works without
it.

- Skills: `market-data-inspection`, `data-quality-audit`,
  `timestamp-integrity`, `data-normalization`
