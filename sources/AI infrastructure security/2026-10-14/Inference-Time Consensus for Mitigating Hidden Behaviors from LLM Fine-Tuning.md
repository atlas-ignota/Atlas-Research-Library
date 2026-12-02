---
type: source
kind: paper
title: "Inference-Time Consensus for Mitigating Hidden Behaviors from LLM Fine-Tuning"
author: ["Narang, Adhyyan", "Tajdini, Artin", "Zhang, Claire", "Morgenstern, Jamie"]
issued: 2026-07-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.23394"
arxiv: "2607.23394"
accessed: 2026-10-14
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Inference-Time Consensus for Mitigating Hidden Behaviors from LLM Fine-Tuning

## Provenance

Found through teacher-mixing searches. Read v1 introduction, §§3–5 and Appendix E from the downloaded PDF. Bibliography verified with the supplied helper.

## Who is behind it

University of Washington researchers evaluate their own proposed consensus decoders on controlled datasets. Shared useful behavior is a deliberately taught joke-ending rule, which limits the interpretation of retained usefulness.

## Facts

- In the numerical animal-preference experiment, union training and adapter averaging "do not eliminate the animal preferences" (§4.2/Figure 3a). As of 2026-07-25 v1; original mixed-source result. Separate models with decoding-time agreement suppress source-specific preferences more strongly. ^f1
- The authors have "not tested whether the student preserves the same separation" if consensus outputs are subsequently distilled (§5). As of v1; original scope statement. Inference protection is not demonstrated removal from a single successor. ^f2

## Views

- Narang and colleagues propose retaining only behavior supported across independent sources. They acknowledge that coordinated sources or fabricated source identities can defeat that distinction, and that every token requires multiple model forward passes (§5). ^v1
