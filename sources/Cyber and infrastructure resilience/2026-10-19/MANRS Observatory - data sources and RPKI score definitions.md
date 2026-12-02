---
type: source
kind: webpage
title: "MANRS Observatory Data Sources"
author: ["MANRS"]
publisher: "MANRS / Global Cyber Alliance"
link: "https://manrs.org/manrs-observatory/data-sources/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MANRS Observatory Data Sources

**Provenance.** The Observatory's own data-source explanation, found through MANRS searches. Also read its linked [routing-information score definition](https://docs.manrs.org/docs/scores/routing-information/) and [metric reference](https://docs.manrs.org/docs/scores/understanding-scores/). Undated pages; retrieved 2026-10-19.

**Who is behind it.** MANRS, operated through Global Cyber Alliance, promotes routing-security adoption and measures conformance. Its score is a designed indicator, not a randomized security-outcome study.

## Facts
- M9 uses APNIC's feed to measure the "average degree to which a network’s users are protected against incorrect announcements" (I-ROV Filtering Rate). As accessed 2026-10-19; original account of a reused APNIC measure, whose [methodology](https://blog.apnic.net/2023/11/09/how-we-measure-rpki-roa-signing-and-route-origination-validation/) was read. This is user/path protection, not proof of local filtering. ^f1
- The documented RPKI score is "score = (fraction valid) − 10 × (fraction invalid)" (Routing Information documentation, RPKI score). As accessed 2026-10-19; original formula. It evaluates announced routes; a score is not simply a percentage of valid ROAs. ^f2

## Views
- MANRS advises operators to fix invalids before unknowns because the score penalizes invalids more heavily (RPKI score). ^v1

## Summary
MANRS combines RIS announcements, five RIR RPKI repositories and other feeds. Separate metrics describe documented routing information, observed incidents and APNIC-measured protection. Consequently, MANRS and APNIC observations are not independent confirmations of ROV adoption. The current documentation also distinguishes raw missing/invalid-route metrics from the resulting score.

## Key numbers
- Invalid fraction receives a tenfold penalty (f2).

## Methods and limits
Scores change with data synchronization, monthly aggregation and which BGP announcements are observed. No live world-score value was obtained. Do not interpret the metric reference's shorthand ROV deployment label as a census of locally configured filters.
