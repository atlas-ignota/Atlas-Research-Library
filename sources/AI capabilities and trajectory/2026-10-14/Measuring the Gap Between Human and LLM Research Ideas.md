---
type: source
kind: paper
title: "Measuring the Gap Between Human and LLM Research Ideas"
author: ["Chen, Ziyu","Zhao, Yilun","Cohan, Arman"]
issued: 2026-07-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.01233"
arxiv: "2607.01233"
accessed: 2026-10-14
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic monoculture and collective diversity"]
found-by: "dot"
written-by: "gpt-6 (Codex), importer codex-2"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Measuring the Gap Between Human and LLM Research Ideas

## Provenance

Imported from dot’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Read main text, limitations and appendices A–C/E; prompt images not inspected. Academic preprint introducing its own taxonomy; independent replication absent.

## Who is behind it

University of Chicago and Yale researchers introduce and evaluate their own ideation taxonomy and automatic annotation pipeline.

## Facts

- The matched corpus contains “11,683 papers”; human ideas are extracted from published work, with reconstructed prior-paper context for models. Appendix A. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Bridge opportunities represent 12.1% of human ideas versus 47.1–64.2% across tested models: “bridge-and-synthesis ideas”. Section 4.2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- Sonnet has “slightly higher bottleneck specificity and lower boilerplate” than humans despite distributional divergence. Section 4.3. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3
- The richer-context ablation supplies “model-generated full-paper summaries”, testing two models on 1,000 inputs, not unrestricted full-text research agents. Appendix E.2. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f4

## Views

Authors favor distributional alignment and less template-driven ideation. Moderate evidence for concentrated one-shot outputs under their taxonomy; matching human category frequencies is not independently validated as scientific merit. ^v1

## Summary

TasteGap compares distributions of published human research contributions with model-generated proposals prompted from reconstructed prior literature. Its taxonomy separates the opportunity a project addresses from the method used to contribute. Model outputs concentrate around bridging and synthesis rather than matching the broader human reference distribution. A richer-context ablation still supplies model-produced summaries, so it does not evaluate unrestricted literature-research agents. Diagnostic specificity is distinct from distributional similarity: Sonnet performs slightly better than humans on some annotator-rated wording dimensions while remaining shifted in category frequencies. Published contributions have undergone selection and development that raw proposals have not, leaving prospective execution and value uncertain.

## Key numbers

- AppendixA: 11,683 matched papers. AppendixE.2: 1,000 inputs, two models.

## Methods and limits

- Published-versus-raw selection mismatch; taxonomy/annotator validity; no prospective outcome test.

Draft’s additional limits: Published human contributions versus raw model proposals confound selection and development stage. Two authors audit 150 annotations while seeing model-assigned labels; no independent blinded expert panel. Reasoning increases divergence in two tested settings, not universally.

## Source check — 2026-10-14

- f1: verified (Appendix A Dataset Details). Published human ideas and model generations are matched by source paper and reconstructed priors. [Primary passage](https://arxiv.org/html/2607.01233).
- f4: verified (Appendix E.2 Full-Paper Context Ablation). Models receive summaries of read full papers; two models, 1,000 sampled inputs. [Primary passage](https://arxiv.org/html/2607.01233).

- No fact repair. Reviewer also confirmed Sonnet specificity/boilerplate exception in §4.3, which bounds a blanket quality-deficit claim. Prompt images were not inspected.

## Versions and access routes

- [Source edition / access route](https://arxiv.org/abs/2607.01233).
- [Source edition / access route](https://arxiv.org/html/2607.01233).
