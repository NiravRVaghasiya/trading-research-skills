# Enterprise value bridge, share count and peer selection

| Field | Value |
|---|---|
| Scope | Equity value to enterprise value; diluted share count; calendarising; choosing comparable companies |
| Used by | `valuation-multiples` (also used in reverse by `dcf-valuation`) |
| Version | 0.1.0 |
| Last reviewed | 2026-12-20 |

## Bridge

```text
Equity value (market capitalisation) = share price × diluted shares
+ borrowings
+ lease liabilities                     (only if the denominator excludes lease costs)
+ preferred shares
+ minority (non-controlling) interests  (because consolidated EBITDA includes them)
+ pension deficit, after tax if chosen
− cash and equivalents                  (excluding trapped or operating cash, if known)
− investments in associates             (because their profit is not in EBITDA)
= Enterprise value
```

Every item at the same date as possible; state the balance-sheet date used.

## Diluted shares

```text
Treasury stock method for options in the money:
New shares = options × (1 − exercise price ÷ share price)
Diluted shares = shares outstanding + new shares from options + shares from
                 restricted units + shares from convertibles if in the money
```

Use shares outstanding at the latest date, not the year's weighted average used
in EPS.

## Aligning periods

**Trailing twelve months** = last fiscal year + current year to date − same
period of last year.

**Calendarising** a fiscal year ending in month m to a calendar year:
CY = (m / 12) × FY ending in that year + ((12 − m) / 12) × FY ending the next year.
State that the second part is a forecast if that year is not complete.

## Choosing peers

1. Write criteria before looking at multiples: business mix, customers, size,
   region, growth, accounting standard.
2. Start broad, then remove names that fail a criterion. Record why.
3. Prefer at least five; three is a minimum.
4. Report the median and interquartile range; the mean is pulled by outliers.
5. Exclude negative or meaningless multiples rather than averaging them;
   record the exclusions.

## Worked calculation

*Synthetic:* 97 million diluted shares at 28.00 = 2,716; debt 300; cash 50; no
leases, minorities or associates → EV 2,966. Peer median 11.5× EBITDA of 209 = EV
2,404 → equity 2,154 → 22.20 per share.

## Common mistakes

- EV/EBITDA with EBITDA after lease costs but EV including leases, or the
  reverse.
- Market value from an old share count after a large buyback or issue.
- Comparing a forward multiple with peers' trailing ones.
