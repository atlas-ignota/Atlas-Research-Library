---
type: source
kind: post
title: "CDR.fyi: Data Methodology, Considerations, & Limitations"
author: ["CDR.fyi"]
issued: 2023-08-07
publisher: "CDR.fyi / Medium"
link: "https://medium.com/@cdr_fyi/cdr-fyi-data-methodology-considerations-limitations-e02c7fd0343c"
accessed: 2026-10-19
tier: 2
areas: ["The field"]
topics: ["Advance market commitments: contracts, delivery and evaluation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CDR.fyi: Data Methodology, Considerations, & Limitations

**Provenance.** CDR.fyi's methodology, linked by its 2024 review; read through a Jina rendering after direct HTTP403. This is the dated methodology edition, not a verified current specification.

**Who is behind it.** The data aggregator explains its own collection and imputation practices; broad market-coverage confidence relies partly on unnamed interviews.

## Facts
- Records capture "claimed purchases and deliveries"; many deliveries lacked independent audit (Data Considerations & Limits). As described August 2023; original methodology disclosure. ^f1
- Pricing is known for "~15% of orders", but the following sentence says pricing extrapolates from 10%; delivery dates are known for about 10% (same section). August 2023 edition; original disclosure, internal percentage inconsistency retained. ^f2
- Frontier member tonnes are "deduplicated in all totals and metrics" (same section). August 2023 edition; original disclosure; overlapping leaderboard entries must not be summed. ^f3
- Missing prices use a method-weighted average or bespoke estimate; missing volumes can be inferred from prices (same section, "price is unknown"). August 2023 edition; original disclosure. ^f4

## Views
- CDR.fyi believes coverage is extensive, citing off-record market interviews; this confidence is not an independent completeness test. ^v1

## Summary
This is a disclosure-based cross-registry dataset with delayed announcements, missing trades and estimated fields. Its perimeter is removals lasting at least 100 years.

## Key numbers
Known-field coverage: f2.

## Methods and limits
Do not transfer old coverage percentages into current datasets without reconfirmation, or treat imputed prices as transaction observations.
