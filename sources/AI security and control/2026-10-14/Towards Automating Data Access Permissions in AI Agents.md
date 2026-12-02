---
type: source
kind: paper
title: "Towards Automating Data Access Permissions in AI Agents"
author: ["Wu, Yuhao", "Yang, Ke", "Roesner, Franziska", "Kohno, Tadayoshi", "Zhang, Ning", "Iqbal, Umar"]
issued: 2026-05-18
publisher: "2026 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP63933.2026.00018"
doi: "10.1109/sp63933.2026.00018"
arxiv: "2511.17959"
license: "https://doi.org/10.15223/policy-029"
tier: 2
bib: verified
retracted: false
accessed: 2026-10-14
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
status: unreviewed
standing: noncanonical
---

# Towards Automating Data Access Permissions in AI Agents

**Provenance.** Delegated reader read methods/results/limits in [author PDF](https://www.franziroesner.com/pdf/wu-agentperms-sp26.pdf); root reopened primary PDF and checked DOI with bib. [Preprint](https://arxiv.org/abs/2511.17959), first posted 2025-11-22, is the same work.

**Who is behind it.** Academic security researchers; government funding and Microsoft gifts.

## Facts

- Prediction analysis retained "7,563 permission decisions from 181 participants" (§5.2.1, p.10). Original study, published 2026-05-18. ^f1
- High-confidence accuracy was 94.4%, with "a coverage of 25.9%" (§5.2.2, p.11). Original held-out prediction results, same date; derived deferral share 74.1%. ^f2
- Hybrid accuracy was "85.1%" (Table 5, p.11), with false-grant/false-denial rates 15.2%/14.8%. Original results, same date. ^f3

## Views

- Authors propose automated preference prediction, with secure enforcement out of scope and usable revocation/uncertain-case interfaces left for future work (§§3.2,6). ^v1

## Summary

Participants judged contextual data-sharing requests with temporary and durable refusal options. Prediction of those choices can reduce some prompts, but preference agreement does not establish task authorization or safe execution.

## Key numbers

94.4% accuracy covers 25.9% of requests (^f2), not the whole workflow.

## Methods and limits

Privacy-primed vignettes; question-level five-fold cross-validation. 205 recruited, two invalid responses removed before later analysis filtering. No live enforcement or escalation-effectiveness test.
