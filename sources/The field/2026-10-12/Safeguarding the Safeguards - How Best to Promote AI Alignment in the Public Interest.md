---
type: source
kind: report
title: "Safeguarding the safeguards: How best to promote AI alignment in the public interest"
author: ["Guest, Oliver", "Aird, Michael", "Ó hÉigeartaigh, Seán"]
issued: 2023-12-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.08039"
arxiv: "2312.08039"
accessed: 2026-10-12
license: "CC BY-NC-SA 4.0 (arXiv listing)"
tier: 2
areas: ["The field", "AI security and control"]
topics: ["Frontier AI policy priorities and strategy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Safeguarding the Safeguards: How Best to Promote AI Alignment in the Public Interest

**Provenance.**
- What it is: an Institute for AI Policy and Strategy (IAPS) report, dated "December 2023" on its cover. It was posted to arXiv on 13 December 2023 and revised on 15 December 2023 (v2, "Added a missing acknowledgement and fixed minor formatting errors").
- Reading: the dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole arXiv v2 PDF (pp.1–35: abstract, executive summary, all sections, appendix and acknowledgements). The references were skimmed only. The copy on IAPS's own site was not opened.
- Bibliographic fields come from `bib`. Its author field prints the third author as "hÉigeartaigh, Seán Ó"; this is corrected here to the PDF's "Seán Ó hÉigeartaigh".

**Who is behind it.**
- Authors: Oliver Guest ("Research Analyst (IAPS)"), Michael Aird ("Affiliate (IAPS)") and Seán Ó hÉigeartaigh ("Programme Director of AI:FAR (CSER)").
- Funding: the acknowledgements thank 17 named readers and "the participants of an IAPS seminar", but give no funding statement. Its current funders include Coefficient Giving and the Survival and Flourishing Fund ([[Governance, History, Independence, and Funding - IAPS]]); that page describes 2026, not 2023. IAPS is also among SFF's 2026 recommended grantees ([[SFF-2026 Main Round S-Process Recommendations Announcement]]).
- Stance: catastrophic-risk-focused strategy writing addressed to funders. It is a conceptual argument, not an empirical study.

## Facts

- Definition used throughout: alignment is "the extent to which an AI system, or AI systems in general, act in a way that the developer intended" (Executive summary, p.2; Introduction, p.6). Alignment to the developer, not to the public good or the end user. ^f1
- Audience: "public interest institutions", defined as "organizations that are trying to act in the public interest, such as governments, international organizations, and philanthropic foundations" (Executive summary, p.2). ^f2
- The four problems are ordered "roughly according to how much we expect them to cause adverse effects, though we have not made a rigorous attempt to rank them, and we do not justify our rankings here" (fn. 6, p.7). ^f3
- Scope: "We leave out of scope here structural risk" (fn. 9, p.9). Only accident and misuse risks are covered. ^f4
- On the authors' own examples of risk-focused alignment work: "Indeed, reviewers sometimes disagreed with the examples that we gave here" (fn. 21, p.14). ^f5
- Repeating Lermen et al. (2023): "it only requires hundreds of dollars and consumer-grade computers to largely remove the safety features added by developers to large language models, if one has the model weights" (Bad principal problem, p.29). As of 2023; the original was not read here. ^f6

## Views

- **Guest, Aird and Ó hÉigeartaigh: fund risk reduction, not usefulness.** Public-interest institutions "should prioritize alignment efforts that have the highest ratio of reducing large-scale risks to increasing usefulness" (p.9). Their reasons: corporate developers already have strong incentives to make systems useful, so risk-focused work is more neglected and less likely simply to replace corporate spending (pp.11–13). ^v1
- **The authors: four ways alignment work can backfire.** (1) The relative progress problem: alignment work can speed capabilities more than safeguards. (2) The false sense of security problem. (3) The dangerous valley problem: alignment makes a system safe enough that the developer deploys it, but not safe enough for society. (4) The bad principal problem: alignment helps a malicious principal (Executive summary, pp.2–3). ^v2
- **The authors: mitigations.** For grant programmes, they warn that diverting alignment money to capabilities work "seems especially high if large amounts of funding are given out through programs with broad scopes and/or unclear definitions of specific safety or alignment issues" (p.17). Their other proposals:
  - External auditors (p.23).
  - Preserving "deployment corrections" through API-only access (p.24).
  - Licensing regimes and a Windfall Clause (p.26).
  - Weight security, compute access controls and limits on open-sourcing the most powerful models (pp.26–29). ^v3
- **The authors: overall optimistic.** "We expect that these problems could generally be sufficiently avoided or mitigated to make public-interest institutions’ efforts to support alignment highly beneficial" (p.32). The introduction puts it more strongly: "we are confident that these can be sufficiently mitigated or avoided" (p.8). No evidence is offered on how often each problem occurs or how large it is. ^v4

## Summary

The paper is written for governments, international bodies and philanthropies that fund AI alignment. Its premise is that alignment work does two things: it reduces accident and misuse risk, and it makes systems more useful to their developers. Companies are already paid to do the second, so public money adds most when it targets work with a high ratio of risk reduction to usefulness. Examples are power-averseness, honesty, anomaly detection and "model organisms" of misalignment.

The core of the paper is a taxonomy of four ways well-meant alignment funding could raise large-scale risk:
1. More useful systems, capability insights or diverted grants could accelerate capabilities faster than safeguards.
2. Superficial alignment, techniques that do not scale, or "safety-washing" could give decision-makers false confidence.
3. Partial alignment could lower risk just enough for a developer to deploy a system whose social risk is still too high (a form of risk compensation).
4. Alignment to a malicious principal makes misuse easier.

For each problem the authors give mitigations: outside expert review and red-teaming of grant theories, cautious sharing of dual-use findings, external auditors, keeping the ability to correct deployments, licensing, and controls on compute and weights. They close by asking funders to assess each effort systematically against three questions. How much does it reduce risk? How much might it raise risk through these problems? Can the increase be mitigated?

The paper is a checklist for judging whether a funded intervention is additional and safe from backfire, written by an organisation. It is from December 2023, so its examples (RLHF, Bing/Sydney, GPT-4-early) and institutional references (a newly formed UK AISI, early Frontier Model Forum) are dated.

## Key numbers

- Four problems (Executive summary, pp.2–3).
- Three assessment questions for funders (Systematically choosing beneficial alignment efforts, p.31).
- 35 pages plus references; arXiv v2 dated 15 December 2023.

## Methods and limits

- This is conceptual analysis with illustrative cases. It does not measure how often each problem occurs or how large it is, and it does not compare funding returns.
- The authors do not justify their ranking of the problems (fn. 6), and they report that reviewers disagreed with their examples (fn. 21).
- Structural risk is out of scope (fn. 9), so competitive and power-concentration dynamics are covered only through the bad principal problem.
- There is no funding statement. IAPS argues from a catastrophic-risk perspective.
- Dated: the recommendations predate the 2024–2026 governance landscape and need checking against current institutions.
