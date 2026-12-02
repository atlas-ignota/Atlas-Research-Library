---
type: "source"
kind: "paper"
title: "A Safe Harbor for AI Evaluation and Red Teaming"
author: ["Longpre, Shayne","Kapoor, Sayash","Klyman, Kevin","Ramaswami, Ashwin","Bommasani, Rishi","Blili-Hamelin, Borhane","Huang, Yangsibo","Skowron, Aviya","Yong, Zheng-Xin","Kotha, Suhas","Zeng, Yi","Shi, Weiyan","Yang, Xianjun","Southen, Reid","Robey, Alexander","Chao, Patrick","Yang, Diyi","Jia, Ruoxi","Kang, Daniel","Pentland, Sandy","Narayanan, Arvind","Liang, Percy","Henderson, Peter"]
issued: "2024-03-07"
publisher: "arXiv"
link: "https://arxiv.org/abs/2403.04893"
arxiv: "2403.04893"
bib: "verified"
license: "CC BY 4.0"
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

# A Safe Harbor for AI Evaluation and Red Teaming

**Provenance.** Read v1 through a parallel reader; root rechecked the provider-policy comparison and OpenAI response. Bibliography verified with bib. Other version: [ICML/OpenReview paper](https://openreview.net/pdf?id=dLojMSgSFW). Associated [open letter](https://sites.mit.edu/ai-safe-harbor/) was read; no visible issue date, so its current signer count is an access-date observation.

**Who is behind it.** University and independent AI evaluators, including researchers affected by access restrictions. Public-interest research advocacy with direct experience; informal discussions are not a representative researcher survey.

## Facts
- Authors say OpenAI broadened protection in response to an early draft to include "academic research related to model safety" (Table3 footnote4; Appendix B). As of March 7, 2024; original authors' account of their interaction. Appendix B dates change to late January and judges scope still ambiguous. This is narrower than full adoption of their proposal. ^f1
- Authors' current associated letter page lists "350+" signers (letter opening). As read October 15, 2026; original campaign tally, not the original March 2024 count. ^f2
- The policy comparison separates API/deeper access, research programmes, legal protection and enforcement/appeals transparency (Table3); authors warn the informal researcher examples have "imperfect sample" (Table2 discussion). As of paper; original descriptive method and limitation. ^f3

## Views
- Longpre et al. recommend two protections: company commitment against legal action and technical access safeguarded from moderation bans through independent review (§§4.1–4.2). Their reasoning is that socially useful testing may elicit exactly the behavior ordinary usage rules prohibit. No estimated impact. ^v1
- They argue developer-selected access schemes cannot replace independent scrutiny (§2.2), because the developer controls who can test and under what publication terms. Attributed governance concern, not evidence that every sponsored evaluation is biased. ^v2

## Summary
The proposal distinguishes legal permission from the practical ability to run an evaluation. A company may promise not to sue yet suspend the account automatically; a selected red-team contract may permit testing yet constrain publication. The letter and paper ask for public-interest protections that extend beyond existing conventional security bounties.

The authors document an actual but partial response from OpenAI during drafting. The current [[OpenAI Security Bug Bounty - scope rewards and researcher safe harbour]] still expressly includes model-issues research and a limited usage-policy waiver. This continuity does not establish every requested technical protection was implemented. Conversely, [[Anthropic Responsible Disclosure Policy - model testing exclusion and safe harbour]] currently excludes model adversarial testing from its general policy. This pass found no basis to label all frontier developers adopters.

## Key numbers
- 350-plus current letter signers (f2); not an outcome metric.

## Methods and limits
Policy inspection and informal researcher discussions, with selection bias and historical version dependence. No systematic legal-dispute, account-restoration or access-chilling effect measurement.
