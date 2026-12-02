---
type: "source"
kind: "paper"
title: "No Easy Way Out: the Effectiveness of Deplatforming an Extremist Forum to Suppress Hate and Harassment"
author: ["Vu, Anh V.","Hutchings, Alice","Anderson, Ross"]
issued: "2024-05-19"
publisher: "2024 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP54263.2024.00007"
doi: "10.1109/sp54263.2024.00007"
arxiv: "2304.07037"
license: "CC BY 4.0 (arXiv v7; DOI metadata instead lists IEEE policy-009)"
tier: 1
bib: "verified"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Infrastructure deplatforming and service migration"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# No Easy Way Out: the Effectiveness of Deplatforming an Extremist Forum to Suppress Hate and Harassment

**Provenance.** IEEE S&P paper; bib DOI lookup verified title/authors/date. Read arXiv v7 PDF, dated April 13, 2024; the arXiv license link confirms CC BY4.0. Versions: [arXiv](https://arxiv.org/abs/2304.07037), [HTMLv7](https://arxiv.org/html/2304.07037 v7), published DOI above. No Easy Way Out - Kiwi Farms deplatforming - Full text.

**Who is behind it.** Cambridge Cybercrime Centre researchers with cybercrime measurement expertise; ERC Horizon 2020 grant949127. Their analysis distinguishes persistent maintainers from casual participants and argues provider-level disruption has limits.

## Facts

- Public-history corpus has "10.1M posts" across48.3k threads and59.2k active users through December 2022 (§3,p.5, prose; rounded values used because exact table alignment was not visually checked). Original collection, not provider telemetry. ^f1
- After September 3, 2022 Cloudflare action, posting initially fell about20% but "the forum was still online at kiwifarms.ru" (§4.1,p.7). DDoS-Guard's September 5 withdrawal further reduced activity. Original retrospective measurements plus chronology, not proof of a global cutoff at Cloudflare's announcement. ^f2
- The paper reports all-domain silence around September 18/19–26, recovery September 27, another outage after the October 22/23 Zayo block, and recovery October 30 (§§2.2,4.1–4.2,pp.3,7). Quote anchor: "recovered a second time on 30 October 2022". These are roughly week-long outages, but conflicting September 18/19 and October 22/23 references prohibit assigning exact first-failure times. ^f3
- It identifies later operator-owned hosting: "hosted on 1776 Solutions" (§4.1,p.7). Operator announcements also describe DDoS-Guard→DiamWall, VanwaTech and self-built protection (§5.3,p.10). Original study reporting announcements; not independent verification of all routing/ownership claims. ^f4
- Core survivors were2529/5159=49.02%; casual survivors6915/52430=13.19%, with1488 newcomers (§5.4,p.11: "49.02%"; "13.19%"). Original username-based cohort analysis; denominators are historical participants, not concurrent monthly users. ^f5
- The main domain regained nearly all domain traffic by October 22 at about half its earlier volume (§4.3,p.8: "albeit at about half the volume"). At points in earlyOctober/November, combined forum+Telegram messages exceeded earlier forum volume (§4.2,p.7). Original analysis; site visits and messages measure different outcomes. ^f6

## Views

- Authors argue distributed forum deplatforming is difficult without incapacitating key maintainers. Their reasoning is repeated provider substitution, competent operator repair and persistent core participation; no numerical probability of future success. They simultaneously observe roughly halved aggregate activity, rather than claiming no effect. ^v1

## Summary

The study follows a broad infrastructure campaign across several providers, domains and two Telegram channels. It combines public forum history, rival-forum posts, Similarweb estimates, search interest and campaign discussion. July–December 2022 observations are split at September 3 and compared using Mann–Whitney tests and Cliff's delta.

The immediate Cloudflare action did not remove all content: traffic and posting continued through alternate domains. Subsequent interventions created intermittent outages, followed by September 27 and October 30 recoveries. Overall activity, traffic and participation declined substantially; most loss came from departure, especially casual users, rather than surviving members posting much less. Core persistence and temporary Telegram displacement complicate evaluation of aggregate effects.

This is a strong source for months-long operational durability and audience change, but a weaker source for exact cutoff times. It is internally inconsistent about all-domain failure September 18 versus19, Zayo October 22 versus23, and the .top suspension date. Those inconsistencies are recorded rather than resolved by choosing one convenient date.

## Key numbers

- About10.1M public posts,48.3k threads,59.2k users (§3,p.5).
- Initial approximately20% posting reduction after Cloudflare; eventual roughly half traffic/activity (§§4.1,4.3).
- Historical core/casual survival49.02%/13.19%;1488 newcomers (§5.4,p.11).

## Methods and limits

- Observational before/after comparisons, not isolated causal attribution to Cloudflare.
- Public posts may miss quick deletion; Similarweb may count unsuccessful visits. No ground truth for offline harm.
- Username matching can misclassify renamed users; rival forum has no user handles.
- Timeline conflicts above; primary provider statements take precedence for decision dates.
