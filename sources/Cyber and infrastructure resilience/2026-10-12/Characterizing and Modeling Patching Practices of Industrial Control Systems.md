---
type: "source"
kind: "paper"
title: "Characterizing and Modeling Patching Practices of Industrial Control Systems"
author: ["Wang, Brandon","Li, Xiaoye","de Aguiar, Leandro P.","Menasche, Daniel S.","Shafiq, Zubair"]
issued: 2017-06-13
publisher: "Proceedings of the ACM on Measurement and Analysis of Computing Systems"
link: "http://dx.doi.org/10.1145/3084455"
doi: "10.1145/3084455"
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
bib: "verified"
accessed: "2026-10-12"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Characterizing and Modeling Patching Practices of Industrial Control Systems

**Provenance.** Read author-hosted [23-page manuscript](https://web.cs.ucdavis.edu/~zubair/files/wang-sigmetrics2017.pdf), especially §§3–4 and 6. Related one-page [conference abstract](https://doi.org/10.1145/3078505.3078524) reports a conflicting under-30% headline; keep both versions here pending reconciliation. On 2026-10-12 the full-text lane ran `bib` (verified, not retracted; issued 2017-06-13; ACM copyright policy) and replaced the bibliographic fields. Because the note is `full-text: unavailable`, the same pass set it to tier 2, following the standing rule that paywalled papers get tier 2 and a link.

**Who is behind it.** Academic measurement researchers and a Siemens coauthor; mixed academic/vendor perspective.

## Facts
- About 20%, 40%, 50% of eligible product populations showed an “increase in average version index” after 7, 30, 60 days (§4.2, p.8). As of 2013–2016 scans; original measurement. ^f1
- S7-1200 version 4.1 first appeared in scans “8 to 10 months” after release (§4.1, p.8). As of 2013–2016 scans; original observation, not a tracked installation. ^f2
- Never-updated products were “removed from the database” (§6, p.19). As of the 2017 manuscript; original selection rule. ^f3

## Views
- Authors argue patching is slow and propose population forecasting; no causal bottleneck estimate. ^v1

## Summary
The headline is easily mistaken for an individual-device patch median. Figure 5 measures aggregate version movement, which can reflect population turnover.

## Key numbers
- 7/30/60-day results concern products, not verified fixes (§4.2).

## Methods and limits
- Internet-visible Shodan populations; cannot reliably follow individual devices; excludes never-updated products (§6).
- Cross-check: §4.1's mid-2015 RomPager fix date conflicts with [Allegro's 2005 date](https://www.allegrosoft.com/allegro-software-urges-manufacturers-to-maintain-firmware-for-highest-level-of-embedded-device-security/). [Check Point](https://blog.checkpoint.com/misfortune-cookie-the-hole-in-your-internet-gateway-3/) also warns fixes can preserve displayed versions. Both primary accounts read; do not use that case's inferred patch timeline.

## Reproduction notice
The manuscript says copying otherwise “requires prior specific permission and/or a fee” (p.1); no full text made.
