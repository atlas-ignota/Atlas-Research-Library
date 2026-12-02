---
type: "source"
areas: ["AI infrastructure security"]
topics: ["Compromised models and systemic deployment risk"]
found-by: "codex-1"
written-by: "gpt-6"
accessed: 2026-10-13
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Risk Analysis Techniques for Governed LLM-based Multi-Agent Systems"
author: ["Reid, Alistair", "O'Callaghan, Simon", "Carroll, Liam", "Caetano, Tiberio"]
issued: 2025-08-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.05687"
doi: "10.48550/arXiv.2508.05687"
arxiv: "2508.05687"
license: "CC BY 4.0"
tier: 3
bib: verified
csl-type: preprint
---

# Risk Analysis Techniques for Governed LLM-based Multi-Agent Systems

**Provenance.** Read [v1 HTML](https://arxiv.org/html/2508.05687v1), especially §§3.3, 4.4.3 and 5.1–5.4. Report dated 29 July; arXiv posted 6 August 2025.

**Who is behind it.** Gradient Institute, supported by Australia’s Department of Industry, Science and Resources. Practitioner guidance; not a catastrophe experiment.

## Facts
- §5.2 examines “standardising on a single agent model across an entire government or multinational corporation”. As of 2025; proposed deployment pattern, not measured government adoption. ^f1

## Views
- Reid and coauthors argue repeated agents can defeat redundancy through common failures; different base models may also share training-driven weaknesses (§3.3). Reasoning is architectural; no quantified confidence or adoption threshold. ^v1

## Deployment conditions
Library inference: one organization can acquire correlated exposure without global adoption. Its operational size, configuration, shared inputs and agent interactions matter. The report primarily assumes organizational control of agent configuration, and acknowledges sparse real-world failure data (§5.1). Applying its framework to adversarial backdoors needs additional attack evidence.
