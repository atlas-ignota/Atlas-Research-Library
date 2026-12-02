---
type: source
kind: post
title: "Red-teaming auto mode: lessons from our first external monitor campaign with Anthropic"
author: ["Apollo Research"]
issued: 2026-07-13
publisher: "Apollo Research"
link: "https://www.apolloresearch.ai/monitoring/pilot-automode-campaign"
accessed: 2026-10-13
tier: 3
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls","Embedded AI evaluations and evaluator stop powers","Monitoring and intervention for internal AI agents","Denial persistence and delegation in AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Red-teaming auto mode: lessons from our first external monitor campaign with Anthropic

**Provenance.** Complete substantive primary pilot account read after following Apollo's embedded-evaluation essay.

**Who is behind it.** Apollo reports its own assessment and markets subsequent monitoring work. Anthropic implementation is stated by the external tester, without a public patch inventory or adopter-authored confirmation here.

## Facts

- Apollo tested Anthropic's auto-mode permission monitor and supplied "actionable recommendations, which Anthropic implemented" (opening). As of 2026-07-13; original tester account of realized uptake. ^f1
- The pilot used "3 types of red-teaming" (opening): attacks inserted into real trajectories, static benchmarks and dynamic off-policy control testing. Same date; original method, not three adopters or deployments. ^f2

## Views

- Apollo names intervention timing, informed user authorization, trust boundaries and monitor visibility as design difficulties. More context improves decisions but increases injection exposure, cost and latency (numbered considerations). No quantitative confidence. ^v1
