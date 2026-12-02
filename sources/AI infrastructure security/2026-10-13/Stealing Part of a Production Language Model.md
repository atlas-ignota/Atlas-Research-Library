---
type: source
kind: paper
title: "Stealing Part of a Production Language Model"
author: ["Carlini, Nicholas", "Paleka, Daniel", "Dvijotham, Krishnamurthy Dj", "Steinke, Thomas", "Hayase, Jonathan", "Cooper, A. Feder", "Lee, Katherine", "Jagielski, Matthew", "Nasr, Milad", "Conmy, Arthur", "Yona, Itay", "Wallace, Eric", "Rolnick, David", "Tramèr, Florian"]
issued: 2024-03-11
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.06634"
doi: "10.48550/arXiv.2403.06634"
arxiv: "2403.06634"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights","Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# Stealing Part of a Production Language Model

**Provenance.** Read v2 July 9 HTML, especially §§1,7.2/Table 3 and defenses, with delegated reading. Bibliography taken from arXiv; bib unavailable in this Codex lane.

**Who is behind it.** Mostly Google DeepMind researchers, with academic and OpenAI coauthors; authorized OpenAI tests. Relevant technical expertise and competitor affiliations; no independent replication here.

## Facts

- Researchers recovered "only a (relatively small) part of the entire model" (§1). As of March–July 2024; original API experiments recovered output projections, not a complete LLM. ^f1
- Table 3 marks larger-model matrix results: "Attack not implemented to preserve security of the weights." (§7.2, dagger). Original measured Ada/Babbage matrix results cost $4/$12, with aligned RMS errors 5×10⁻⁴/7×10⁻⁴; GPT-3.5 dimension was measured, full-layer cost estimated. ^f2

## Views

- Carlini and colleagues recommend limiting revealing API features; interface changes followed disclosure. Whole-transformer extraction remains future work, without quantified feasibility. ^v1

## Summary

This is precise component recovery through an inference interface rather than theft from storage. It uses the low-rank output projection and API logit information to recover a final matrix up to symmetries. The production result is valuable because it reaches deployed proprietary models. It remains narrow: measured matrix recovery and estimated recovery of another model are different claims.

**Library inference.** An evidence ledger should specify the recovered object before saying model extraction worked. A matrix, an architectural dimension, a functionally equivalent student and a complete checkpoint imply different losses and different defenses. Component disclosure can still matter, but it does not automatically enable independent deployment of the original model. The relevant comparison is between an attack's actual endpoint and the asset boundary a proposed control protects.

For a feasibility update, publication timing also matters. RAND already cited the March preprint in its June 2024 edition. Treating the later revision or conference appearance as a newly discovered attack would double-count evidence available to its experts. The appropriate addition is a clearer account of what the experiment established, alongside the remaining gap for complete frontier weights. Future evaluation should report matrix fidelity separately from useful independent-model capability and should test the current interface rather than extrapolate from a patched historical one.

## Key numbers

- Ada/Babbage matrix recovery: $4/$12; aligned RMS error 5×10⁻⁴/7×10⁻⁴ (Table 3; ^f2).

## Methods and limits

Authorized API experiments; logprobs/logit bias and rank assumptions matter. Interface mitigations and unimplemented rows prevent extrapolation to arbitrary current APIs.
