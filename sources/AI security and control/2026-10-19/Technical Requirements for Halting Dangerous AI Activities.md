---
type: "source"
kind: "paper"
title: "Technical Requirements for Halting Dangerous AI Activities"
author: ["Barnett, Peter", "Scher, Aaron", "Abecassis, David"]
issued: "2025-07-13"
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.09801"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["AI shutdown capability duties and verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
arxiv: "2507.09801"
license: "https://creativecommons.org/licenses/by/4.0/"
status: "unreviewed"
standing: "noncanonical"
---

# Technical Requirements for Halting Dangerous AI Activities

**Provenance.** Found through legal/technical shutdown searches and the MIRI research page. Delegated reader read main sections 1–6 and Appendix A of the actual fetched [PDF](https://arxiv.org/pdf/2507.09801); root inspected source text. Bib verified the arXiv title, authors and date. Workshop on Technical AI Governance at ICML 2025. Other version/landing page: https://techgov.intelligence.org/research/technical-requirements-for-halting-dangerous-ai-activities . A shared landscape report cites this work, but is a different synthesis, not a source note for the paper.

**Who is behind it.** All three authors list the Machine Intelligence Research Institute (p. 1). Research and advocacy perspective favouring retention of a coordinated-halt option; the associated workshop description calls the ideas nascent. No operational enforcement trial or independent readiness validation. Copyright 2025 authors; arXiv explicitly links a CC BY 4.0 reuse licence.

## Facts

- The authors describe their readiness/dependency scores as "These assessments are preliminary best estimates and subject to refinement" (section 5, printed p. 4). Original methodological disclosure, July 2025 paper read October 19, 2026. These are expert judgments, not measured shutdown success rates. ^f1

## Views

- Barnett, Scher and Abecassis warn: "Tracking down rogue AIs could be very difficult or effectively impossible" (Appendix A, printed p. 8). Their reason is execution/copy dispersal beyond known datacenters; no probability is assigned. They regard locating execution and limiting spread/resource acquisition as separate emergency tasks before or alongside interruption. ^v1
- The authors propose combining compute controls, model-weight security and limits on proliferation with response capacity; they distinguish training, inference and post-training restrictions (sections 2–5, pp. 1–4). The emergency appendix adds societal circuit breakers to limit cascading harm. These are proposed technical-governance foundations, not assertions that one model button can implement a global halt. ^v2

## Summary

The paper inventories interventions needed for different plans to halt dangerous AI activities. It separates training, inference and post-training and maps interventions to proposed governance plans. Candidate mechanisms include chip location and manufacture controls, compute monitoring, model security and limiting proliferation. These need different institutions and deployment conditions; stopping one known job is a narrower task than preventing dangerous capability development everywhere.

Appendix A treats emergencies separately from ordinary enforcement. A responder may need to find where an AI runs, limit spreading and access to resources, and then interrupt dangerous activities. Known datacenter execution is a more tractable target than distributed consumer-compute copies. This is directly relevant to a legal capability duty's scope: a requirement cannot be evaluated without identifying the controlled execution and what is expected to happen outside it.

Readiness grades and dependency assessments are expressly preliminary author judgments (section 5, p. 4). Some interventions lack functional prototypes; the paper does not supply a tested end-to-end global stop capability, quantified reliability, legal compliance assessment or prescribed statutory wording. It is best used for dependencies and technical limits, not as evidence that existing laws are complied with. Table 1's extracted row/column assignments were not independently checked, so this note takes no quantitative grade from that table.

## Key numbers

No measured shutdown latency, coverage or success probability. Readiness categories are qualitative; no table grade is reproduced.

## Methods and limits

Structured intervention inventory and qualitative dependency assessment, plus an emergency appendix. No experimental global-halt validation. Authored by advocates of reducing catastrophic AI risk through coordinated control. Full text is the fetched arXiv edition under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); original copyright attribution retained.
