---
type: "source"
kind: "paper"
title: "Privacy-Preserving Mechanisms Enable Cheap Verifiable Inference of LLMs"
author: ["Pal, Arka","Zahran, Louai","Gvozdjak, William","Potti, Akilesh","Goldblum, Micah"]
issued: "2026-02-19"
publisher: "arXiv"
link: "https://arxiv.org/abs/2602.17223"
arxiv: "2602.17223"
original: "https://arxiv.org/html/2602.17223v1"
version: "Read v1 dated 2026-02-19; bibliographic issued date from bib"
accessed: "2026-10-20"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Verifiable LLM inference protocols and checking assumptions"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Privacy-Preserving Mechanisms Enable Cheap Verifiable Inference of LLMs

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Privacy-Preserving Mechanisms Enable Cheap Verifiable Inference of LLMs.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://arxiv.org/html/2602.17223v1); this is a source reading, without experimental replication.

## Who is behind it

Pal, Arka; Zahran, Louai; Gvozdjak, William; Potti, Akilesh; Goldblum, Micah produced the source. The findings and limits below are attributed to this source; no independent replication was checked.

## Facts

- Protocol 2 learned noise prediction reaches approximately 99% classification accuracy with 100 noise classes on Llama-3.2-1B/FineWeb-Edu. This is the reported prediction-classification metric, not measured 99% whole-request verification assurance. AppendixF specifies 40,000 samples,80/20 train-validation split,500 training steps, batch 64, sequence length 256. Exact excerpt: "classification accuracy" (Section5.3, Results; evaluation model/dataset in section opening). As of 2026-02-19 version1. Original author experiment; selected figures are stated in prose, no flattened-table numeric inference. ^f1
- Authors report approximately 15 times faster generation/prover runtime for Protocol 2 with SIGMA than zkLLM at generation lengths 1,2,5,10,50,100 tokens. Both use Llama-2-7B on the same A100 hardware; SIGMA prompt 131 tokens includes 128 original plus 3 sentinels, zkLLM prompt 128. Network assumptions: LAN 0.05 ms/9.4 Gbps; WAN 60 ms/305 Mbps. This is not an equal-assurance comparison: authors explicitly distinguish security assumptions and statistical guarantees. Exact excerpt: "across all response lengths" (Section7, paragraph before Table2; experimental setup and Discussion). As of 2026-02-19 version1. Original author benchmark; comparison conditions and approximate speedup stated in prose. ^f2

## Views

- Authors acknowledge "we have neither perfect soundness nor completeness" (Section 5.4), despite the approximately99% noise-prediction classification result. ^v1
- Authors state inference guarantees are "not directly comparable to those produced by ZK methods" (Section 7, Discussion): their SMPC setting relies on non-collusion, and the verifier depends on empirical NoisePredictor accuracy. ^v2

## Summary

The authors propose using privacy mechanisms to hide sentinel tokens that reveal which model an inference provider ran. Protocol 2 additionally injects noise and trains lightweight modules to check computation at other token positions. On Llama-3.2-1B and FineWeb-Edu, noise prediction reaches approximately 99% classification accuracy over 100 classes. The authors acknowledge imperfect soundness and completeness; this result is not a 99% whole-request verification guarantee. Their generation benchmark reports approximately 15-fold speedup versus zkLLM using Llama-2-7B on an A100, with 128 original prompt tokens plus 3 sentinels and generation lengths from 1 to 100 tokens. The comparison includes SIGMA privacy inference but has different assurance assumptions from ZK. Trusted cache preparation and module training are amortized setup costs, and user-side learned-module computation remains necessary.

## Methods and limits

Primary version 1 HTML: byline/affiliations/license,Abstract,Threat Model,Sections 4.1-4.2,5.1-5.4,6,7 and AppendixF training details. arXiv abstract submission history checked for February 19 issue date.

Ritual-affiliated authors evaluate their own protocol, with MIT/Columbia affiliations stated. No independent validation, source-code inspection, artifact execution or replication. Public weights and input computational-indistinguishability assumed; external adversaries excluded. SMPC needs non-collusion; confidentiality failure undermines hiding assumptions. Section 4 marginal-extra-token costs explicitly exclude underlying privacy-scheme overhead. No independent mathematical critique or sequence-level error calculation performed; omit the draft speculative critique of Section 7 cache-lookup accounting.

## Import checks and corrections

- Preserve two checked results but explicitly label99% as noise-prediction classification accuracy, not request-level soundness or detection probability.
- State15x comparison model,hardware,prompt and generation-length conditions; do not equate guarantees to ZK.
- Delete draft unverified mathematical or cost-accounting critique; retain only explicit source statements about extra module computation and amortized setup.
- Use parent bib metadata; no bib command run by this reader.

**Full-text handling.** Tier2 as requested; no fulltext candidate needed.

## Source and versions

- https://arxiv.org/html/2602.17223v1
