---
type: "source"
kind: "paper"
title: "In-House Evaluation Is Not Enough: Towards Robust Third-Party Flaw Disclosure for General-Purpose AI"
author: ["Longpre, Shayne","Klyman, Kevin","Appel, Ruth E.","Kapoor, Sayash","Bommasani, Rishi","Sahar, Michelle","McGregor, Sean","Ghosh, Avijit","Blili-Hamelin, Borhane","Butters, Nathan","Nelson, Alondra","Elazari, Amit","Sellars, Andrew","Ellis, Casey John","Sherrets, Dane","Song, Dawn","Geiger, Harley","Cohen, Ilona","McIlvenny, Lauren","Srikumar, Madhulika","Jaycox, Mark M.","Anderljung, Markus","Johnson, Nadine Farid","Carlini, Nicholas","Miailhe, Nicolas","Marda, Nik","Henderson, Peter","Portnoff, Rebecca S.","Weiss, Rebecca","Westerhoff, Victoria","Jernite, Yacine","Chowdhury, Rumman","Liang, Percy","Narayanan, Arvind"]
issued: "2025-03-21"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.16861"
arxiv: "2503.16861"
bib: "verified"
license: "CC BY-SA 4.0"
tier: 1
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["Legal protection and disclosure terms for AI safety research"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In-House Evaluation Is Not Enough: Towards Robust Third-Party Flaw Disclosure for General-Purpose AI

**Provenance.** Parallel reader read arXiv v2, March 25; root checked central provider recommendations. Bibliography verified with bib. Other version: [ICML/PMLR](https://proceedings.mlr.press/v267/longpre25a.html), titled Position: In-House Evaluation Is Not Enough. Towards Robust Third-Party Evaluation and Flaw Disclosure for General-Purpose AI. It is the same work, not independent evidence.

**Who is behind it.** Academic, civil-society, security-platform and developer-affiliated authors; views are personal. HackerOne/Bugcrowd contributors have a commercial interest in disclosure infrastructure. Domain expertise supports institutional design, not an empirical claim that bounties work.

## Facts
- The proposed report template includes model/system version, time, reproduction steps, policy violation, context and tags, with frequency estimates for probabilistic failures (§4.1: "AI Flaw Report"). As of March 25, 2025; original proposed specification, not an adopted standard. ^f1
- Authors identify legal threats and account suspension as distinct barriers; proposed provider checklist separates "Legal Access Protections" from "Moderation-Exempt Research Access" (§4.2). Same as-of; original design distinction. ^f2

## Views
- Longpre et al. recommend broadly scoped developer programmes with legal protection and real handling capacity: "A company email address does not support these objectives." (§4.2). Their reasoning is that reproducible report intake, tracking, acknowledgement and follow-up exceed a mailbox. No effect estimate. ^v1
- They propose an AI disclosure coordination center to route transferable flaws across providers, downstream users and relevant authorities (§4.3). Shared models/data/integrations make one-vendor disclosure insufficient; governance and operating details remain unresolved. ^v2
- They recommend good-faith testing rules and vetted access or appeals to prevent moderation from silently disabling approved research (§§4.1–4.2). Legal non-suit alone does not preserve technical access. ^v3

## Summary
The paper broadens software vulnerability disclosure into an AI flaw-reporting institution. A flaw may be stochastic, transferable across providers or a harmful behavior without a conventional code defect. The authors therefore separate the report format, permission to investigate, coordinated routing and developer handling obligations. Reward payments can be one incentive but do not replace these functions.

The proposal provides concrete adoption requirements: somebody must operate intake and triage, assign affected versions, coordinate multiple firms, and resolve research-account problems. It also helps explain gaps in existing programmes: excluded content failures may still warrant public-interest assessment, and an invitation-only NDA programme may offer useful access without supporting independent publication.

This is a position paper, not a study of report yield, payment efficiency or causal patch acceleration. It explicitly leaves important mitigation, triage and coordination governance questions for further work. Its strongest contribution is a specification against which actual programmes can be compared, rather than evidence that a new coordination center already exists or has improved safety.

## Key numbers
No programme payment total or measured disclosure-to-fix effect reported; checklist structure is the main deliverable.

## Methods and limits
Cross-disciplinary institutional proposal informed by existing disclosure practice; no randomized or longitudinal programme evaluation. Declared personal views and platform affiliations matter when assessing recommendations.
