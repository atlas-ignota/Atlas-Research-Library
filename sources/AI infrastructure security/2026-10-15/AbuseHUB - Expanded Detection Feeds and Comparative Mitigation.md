---
type: source
kind: report
title: "Evaluating the Impact of AbuseHUB on Botnet Mitigation"
author: ["van Eeten, Michel", "Lone, Qasim", "Moura, Giovane", "Asghari, Hadi", "Korczyński, Maciej"]
issued: 2016-12-09
institution: "Delft University of Technology"
edition: "Final report, public version; arXiv v1 posted 2016-12-09"
number: "arXiv:1612.03101v1"
arxiv: "1612.03101"
doi: "10.48550/arXiv.1612.03101"
link: "http://arxiv.org/abs/1612.03101"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Abuse reporting and provider response"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
publisher: "arXiv"
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/AbuseHUB - Expanded Detection Feeds and Comparative Mitigation.md"
---

# Evaluating the Impact of AbuseHUB on Botnet Mitigation

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Public final report dated May 25, 2016; arXiv v1 posted December 9. Methods, comparative results and conclusions read; plots uninspected.

The importer checked facts f1 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/abs/1612.03101v1). Bibliography verified with the library bib helper using `1612.03101`; identifier lookup and retraction flag succeeded.

## Who is behind it
TU Delft analysts; commissioned by the Netherlands Ministry of Economic Affairs, which co-funded AbuseHUB.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- AbuseHUB’s "increasing number of feeds" included Shadowserver, Spamhaus XBL and Microsoft/AOL feedback; quality indicators accompanied reports (§6.2, pp.56–57). Source as of 2016-05-25. ^f1
- In 2015, the Dutch ISP aggregate ranked 52–59 among 60 countries across six global feeds, "normalized by million subscribers"; higher ranks are cleaner (Table 3.4, p.29; p.55). Source as of 2016-05-25. ^f2
- Launch-effect "evidence is inconclusive": improvement preceded operational launch (§6.1, p.55). Source as of 2016-05-25. ^f3

## Views
Authors judge shared information substantially improved (§6.2). Library inference: credible operational enrichment, not a quantified causal cleanup effect. ^v1

## Summary
The evaluation offers evidence that pooling botnet feeds enriched information available to Dutch ISPs. Its country rankings and pre-launch improvements do not identify the platform's causal effect on cleanup. IP-based telemetry and differing feed windows also limit comparisons; they do not count uniquely infected or durably remediated devices.

## Key numbers and locations
- 2015 Dutch ISP ranks 52–59 of 60; six global feeds (Table 3.4, p.29; f 2).

## Methods and limits
Eight feeds have unequal windows ending November 30, 2015 (Table 1.2). Daily IPs are not unique infected devices. The 62-country general comparison differs from the 60-country ISP comparison. Unreconciled membership aggregates omitted; no eradication verification.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
