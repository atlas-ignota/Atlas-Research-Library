---
type: "source"
kind: "report"
title: "ROCA Vulnerability and eID: Lessons Learned"
author: ["Estonian Information System Authority (RIA)"]
issued: "2018"
publisher: "Estonian Information System Authority"
link: "https://www.ria.ee/sites/default/files/documents/2022-11/Roca-vulnerability-and-eID-lessons-learned-2018.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
reviewed-url: "https://www.ria.ee/sites/default/files/documents/2022-11/Roca-vulnerability-and-eID-lessons-learned-2018.pdf"
---

# ROCA Vulnerability and eID: Lessons Learned

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete four-page brief read; publication day unstated.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.ria.ee/sites/default/files/documents/2022-11/Roca-vulnerability-and-eID-lessons-learned-2018.pdf>).

## Who is behind it
Estonia’s digital-identity administrator RIA: direct implementation knowledge, with reputational incentives.

## Facts
- RIA records remote-update "downtime" following the October 31, 2017 public update call; systems stabilised by November 2 (p. 4). As of 2026-10-15 reading; original source account. ^c2i1209-43-f1
- Affected certificates were "suspended" November 3, allowing subsequent updating; unupdated certificates were revoked April 1, 2018, ending update eligibility (pp. 3–4). As of 2026-10-15 reading; original source account. ^c2i1209-43-f2
- By revocation, 94% of cards previously "electronically used" were updated; RIA reports 494,000 renewals, 354,000 remote. Not 94% of all affected cards; usage window and denominator unspecified (pp. 3–4). As of 2026-10-15 reading; original source account. ^c2i1209-43-f3

## Views
RIA credits remote renewal and pre-existing cryptographic alternatives with limiting disruption (pp. 2–3). Implemented renewal supports this resilience mechanism, but the greater disruption without those options is an untested counterfactual. ^c2i1209-43-v1

## Methods and limits
Administrator retrospective, timeline and aggregate usage counts, not independent availability testing. Normal aggregate transactions do not establish uninterrupted access for every person or service. Suspension, renewal and revocation have different denominators and endpoints; the brief does not measure individual downtime.

## Summary

RIA's brief describes Estonia's response to the ROCA vulnerability by moving to a different cryptographic system and enabling remote credential updates. Suspension left a path to recovery, while later revocation ended update eligibility. High update uptake is reported among electronically used cards, a narrower denominator than every affected card. This is concrete implementation evidence for prearranged credential replacement, while aggregate digital-use statistics cannot establish uninterrupted access for each user.

## Key numbers

- 94% of previously electronically used cards updated (p. 3).
- 494,000 renewals, 354,000 remote (p. 3).
- Suspension Nov. 3, 2017; revocation Apr. 1, 2018 (p. 3).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at brief summary, p. 3 and brief summary, p. 3. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

