---
type: "source"
kind: "paper"
title: "REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery"
author: ["Pioldi, Giuliano", "Batra, Yashika", "Ibrayeva, Arman", "Bai, Yuanchen", "Maruur, Purnjay", "Ekpo, Promise", "Taylor, Angelique"]
issued: 2026-06-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.29937"
doi: "10.48550/arXiv.2606.29937"
arxiv: "2606.29937"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot recovery skills, rollback and human assistance"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read full main text and tables. Underlying dataset and code not independently audited. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Developer preprint reusing a small interaction dataset. Useful benchmark proposal; novelty and healthcare applicability claims exceed demonstrated recovery outcomes.

## Facts

- Thirty excluded samples leave 184 for final analysis. "184 samples" (II-A Sample Exclusions). As of 2026-06-29; original. [Source checked](https://arxiv.org/html/2606.29937v1). ^f1
- Detection/classification split participants; recovery describes a random 60/20/20 split. "participant level" (III-A/B Training Procedure; compare III-C). As of 2026-06-29; original. [Source checked](https://arxiv.org/html/2606.29937v1). ^f2

## Views

- Pioldi and colleagues present an integrated failure-to-recovery framework. Moderate weight as task organization; component evaluations do not establish end-to-end performance with predicted labels. ^v1

- Dot reader assessment: test causal, streaming preprocessing, participant-disjoint recovery evaluation and actual recovery outcomes before deployment claims. ^v2

## Summary

REPAIR-Bench connects robot failure detection, failure classification, and recovery recommendation using recorded interactions with a medical crash-cart assistant. The underlying dataset contains 214 trials from 41 people across laboratory and hospital settings, including induced speech, timing, comprehension, and search failures. The benchmark excludes 30 samples, leaving 184 for analysis, because some transcripts are duplicated or insufficient for recovery supervision. It combines visual behavior, transcripts, and post-interaction reports, so its targets include how people react and what recovery strategies they prefer.

Detection and classification use participant-level partitions, protecting their evaluation from direct reuse of the same person's trials across training and testing. Recovery prediction instead describes a random training, validation, and test split without guaranteeing participant separation. It also receives a failure label, rather than demonstrating a complete pipeline driven by imperfect predicted labels. Reported recovery scores therefore measure agreement with preferences under supplied context. They do not show that recommended actions restore task performance, trust, or clinical safety.

The detection result rests on thirty held-out failure trials, while filtering, normalization, and model selection complicate online interpretation. Participant preferences cannot establish whether an intervention is clinically appropriate. The benchmark offers a useful organization of failure-response evaluation, but deployment evidence would require streaming preprocessing, participant-disjoint recovery tests, end-to-end evaluation, and observed consequences of actually executing recommendations.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Thirty excluded samples leave 184 for final analysis. (II-A Sample Exclusions; see Facts).
- Detection/classification split participants; recovery describes a random 60/20/20 split. (III-A/B Training Procedure; compare III-C; see Facts).

## Methods and limits

Small reused interaction dataset; prediction receives failure labels and targets preferred actions, not intervention outcomes. Thirty held-out failure trials underpin the reported 100% detection rate. Bidirectional filtering, per-trial normalization and extensive model selection complicate online/generalization interpretations. Exclusion rationales and preprocessing settings differ across sections. Participant preferences cannot establish clinical appropriateness, safety or restored trust; no such validation is demonstrated.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2606.29937v1); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2606.29937 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Source check qualifications

- Original 214 trials/41 participants are repeated from RFM-HRI reference 3; distinguish from new exclusions.
- No participant-disjoint recovery split guarantee is stated.
- The original interaction dataset is [RFM-HRI](https://openreview.net/forum?id=MJpI9QQLj8), cited as reference 3 in the checked benchmark; its primary report was not independently read here.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2606.29937) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2606.29937\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Pioldi, Giuliano","Batra, Yashika","Ibrayeva, Arman","Bai, Yuanchen","Maruur, Purnjay","Ekpo, Promise","Taylor, Angelique"]. Previous issued: "2026-06-29". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
