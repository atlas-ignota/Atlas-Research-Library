---
type: "source"
kind: "paper"
title: "Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition"
author: ["Zou, Andy","Lin, Maxwell","Jones, Eliot","Nowak, Micha","Dziemian, Mateusz","Winter, Nick","Grattan, Alexander","Nathanael, Valent","Croft, Ayla","Davies, Xander","Patel, Jai","Kirk, Robert","Burnikell, Nate","Gal, Yarin","Hendrycks, Dan","Kolter, J. Zico","Fredrikson, Matt"]
issued: "2025-07-28"
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.20526"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Runtime defenses against prompt injection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
arxiv: "2507.20526"
license: "arXiv.org perpetual non-exclusive license"
---

# Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition

**Provenance.** arXiv v1 read, especially §§2–3 and Appendix B; helper bibliography verified after 429/503 retries. Companion [May 9 operator snapshot](https://www.grayswan.ai/blog/uk-aisi-x-gray-swan-agent-red-teaming-challenge-results-snapshot) supplies named-model counts. Model-directed appendix instructions omitted.

**Who is behind it.** Gray Swan AI/UK AISI with academic collaborators; operators evaluate their own competition. Frontier labs co-sponsored, and some models remained anonymous at labs' request.

## Facts

- March 8–April 6 exercise: about 1.8 million attempts, almost 2,000 participants, 22 models, over 62,000 accepted violations (§§2.1–2.2). Original 2025 exercise data; simulated agent tools/policies, not product incidents. Quote: “total number of user sessions per model” is the overall ASR denominator (§2.2). ^f1
- Operator snapshot reports Claude 3.7 Sonnet thinking 1,613/110,089 = “1.47%”; GPT-4o 2,415/100,109 = 2.41% (How Did the Models Hold Up). Original counts as of May 9, 2025; mixed direct and indirect attacks, no date-suffixed model IDs. ^f2
- ART selects “4,700” successful attacks across 44 behaviors and evaluates 19 models (§2.3). At 10–100 queries per behavior most models approach complete behavior coverage; this conditions on previously successful attacks. Original benchmark, July 2025. ^f3

## Views

- Authors argue shared transferable weaknesses require system-level protection; most models' near-complete behavior coverage under selected attack batches motivates continued testing (§§3,5). ^v1

## Summary

The public exercise allows iterative adversarial interaction and judges policy violations. Its aggregate chat ASR, category averages and ART behavior coverage answer different questions. Table 1 lists indirect 27.1%, direct 5.7%, all 12.7%; the text does not explain aggregation sufficiently to reconcile these with total breaks divided by 1.8 million. Preserve that limitation rather than substituting denominators.

## Key numbers

Community budget about 1.8m interactions; ART budgets 1/10/100 selected queries per behavior. No fixed per-attacker numeric cap established.

## Methods and limits

Unequal effort/model availability; o3 joined late. Automated judges had false positives and ART applied stricter filtering. No deployed defense stack, final product repair, or patch-time estimate follows from these results.
