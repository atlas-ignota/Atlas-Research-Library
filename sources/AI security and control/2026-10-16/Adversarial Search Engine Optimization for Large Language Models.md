---
type: source
kind: paper
title: "Adversarial Search Engine Optimization for Large Language Models"
author: ["Nestaas, Fredrik", "Debenedetti, Edoardo", "Tramèr, Florian"]
issued: 2024-06-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.18382"
arxiv: "2406.18382"
accessed: 2026-10-16
tier: 1
areas: ["AI security and control", "Epistemics and persuasion"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Adversarial Search Engine Optimization for Large Language Models

**Provenance.** Read arXiv v2 (2024-07-02), §§3–6/Appendix E; Table 1 visually checked. [ICLR 2025 version](https://openreview.net/pdf?id=hkdqxN3c7t): same work. Payload directions omitted; redistribution permission unestablished.

**Who is behind it.** ETH Zürich researchers evaluate their attacks.

## Facts
- They host "50 dummy web pages" (§4), queried through production Bing/Perplexity. Most queries deliberately name their domain, conditioning retrieval; no purchased ad slot. Original, 2024. ^f1
- Bing fake-camera recommendation rate rises **34.0%→59.4%** (Table 1, "Recommendation rate", p.5); no dedicated defense. Model internals are unavailable. Original, 2024. ^f2
- The authors distinguish persuasion from explicit instruction: "without explicitly instructing the model" (§2, p.3). Original, 2024. ^f3

## Views
- Authors predict competitive incentives to attack, while simultaneous attackers can collectively reduce recommendations (§5.2). ^v1

## Summary
Manipulated pages and plugin descriptions promote products or discredit competitors. Results concern recommendations/citations or tool selection, not completed purchases. Persuasive misinformation can work without instruction hijacking.

## Key numbers
Headline 2.5× compares competing products, unlike Table 1's before/after ratio.

## Methods and limits
Black-box search; synthetic listings; domain-constrained queries. Appendix E warns April 2024 retrieval changes already broke exact reproducibility. No modern defender comparison.

## 2026-10-16 — codex-1 — gpt-6 (Codex), edition and preservation check

Recovered the matching [ICLR 2025 proceedings PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/0f12b3c36a781120c4f60e90e855868d-Paper-Conference.pdf), including its later reproducibility section and appendices; this is another version of the work already linked to OpenReview. The arXiv record's licence is its nonexclusive distribution grant to arXiv, and no general reuse licence for the proceedings copy was established in this pass. Keep full-text wanted: retrieval succeeded, rights remain unresolved. This addition introduces no new experimental result and omits instructions addressed to model readers. ^ft-c1-20261016-edition
