---
type: "source"
kind: "paper"
title: "Seeing, Saying, but Not Using: From Reportable Spatial Facts to Usable States in Multimodal Large Language Models"
author: ["Zhang, Jinchang","Lu, Guoyu"]
issued: "2026-10-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02876"
arxiv: "2610.02876"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["AI capabilities and trajectory","Robotics and autonomous weapons"]
topics: ["Validity of AI behavioural and social evaluations"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Seeing, Saying, but Not Using: From Reportable Spatial Facts to Usable States in Multimodal Large Language Models

**Provenance.** Imported the dot draft from inbox/dot 2026-10-13. A delegated reader checked two primary-source passages in this session; the importer reviewed the returned evidence and wrote this note. Read v1 header/affiliation, abstract, diagnostic design/results, OSS representation/alignment passages, section 5.4 and Appendix P interpretation boundaries. Did not audit all splits, activation ledgers, source images or code. The source contains experimental text aimed at AI models; that text is omitted. Editions/copies: [arXiv edition](http://arxiv.org/abs/2610.02876); [arXiv edition](https://arxiv.org/abs/2610.02876); [arXiv edition](https://arxiv.org/html/2610.02876v1).

**Who is behind it.** Zhang and Lu, Intelligent Vision and Sensing Lab, Indiana University Bloomington. Authors develop and evaluate their own benchmark/supervision method; no physical deployment trial or independent replication audited.

## Facts

- Direct, full-transition and explicit-state conditions are independent requests. Qwen3.5-9B correctly reports initial state on 100/160 sequences; 50/100 fail full transformation and all 50 are rescued by explicit state. Exact excerpt: "a separate request" ([section 3.1; Table 2; section 5.3](https://arxiv.org/html/2610.02876v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f1
- PairAcc excludes Unknown examples, whereas ClaimAcc includes them. Fine-tuned paired classification gains can coexist with more definite judgments when evidence is insufficient. Exact excerpt: "reduced Unknown recall" ([section 5.4](https://arxiv.org/html/2610.02876v1)). As of the source edition examined on 2026-10-13; original source description or reported result, including model assumptions where specified. ^f2

## Views

- Zhang and Lu propose supervising reusable state representations and transformations so spatial facts can support operational reasoning across contexts. No quantitative confidence level was stated in the passages examined. ^v1
- Checker assessment: successful reporting in an independent request cannot prove knowledge was present or used in a failed run; uncertainty-sensitive metrics remain essential. This is an importer inference. ^v2

## Summary

The paper separates reporting a spatial fact from successfully using it in a transformation. SpaceConflict covers local facts, relations, consistency across observations and transformed states through Supported, Contradictory and Unknown judgments. A diagnostic compares direct-state reporting, a full transformation and a transformation supplied with the correct initial state. These are separate requests on the same sequence, not successive steps in one observed internal computation. For Qwen3.5-9B, 100 of 160 sequences have correct direct reports; fifty of those fail the full transformation, and supplying the state rescues all fifty.

Operational State Supervision adds canonical representations of shared facts across contexts and supervision of intermediate state trajectories. It aims to align reporting with the role a state must play in later reasoning. However, improved paired judgment accuracy is distinct from appropriate uncertainty: PairAcc excludes Unknown examples, and the reported gains coexist with reduced recall of insufficient evidence. Training can therefore improve discrimination of matched conflicts while making unsupported definite judgments more common.

The inferential target is cross-condition behavior and benchmark improvement. Appendix P explicitly says the diagnostic does not establish that the correct state existed inside a failed computation or locate a unique perception, binding or readout bottleneck. Oracle input changes information and task organization together. Model-specific and relation-specific counterexamples further limit extrapolation to arbitrary three-dimensional dynamics or embodied planning.

## Key numbers

- Direct, full-transition and explicit-state conditions are independent requests. Qwen3.5-9B correctly reports initial state on 100/160 sequences; 50/100 fail full transformation and all 50 are rescued by explicit state. (section 3.1; Table 2; section 5.3; see Facts.)

## Methods and limits

Matched independent diagnostic requests on 160 count sequences from 80 visual worlds, plus a non-count relation panel; conditional failure/rescue metrics; canonical state alignment and trajectory supervision. PairAcc excludes Unknown; ClaimAcc includes it.

## Source check

The two sampled draft quotations held. Only the checked fact passages are retained as fact blocks; unsampled draft quotations are not promoted. Read v1 header/affiliation, abstract, diagnostic design/results, OSS representation/alignment passages, section 5.4 and Appendix P interpretation boundaries. Did not audit all splits, activation ledgers, source images or code. Bibliography and retraction status use the successful helper output; its date can describe the first publication while the read URL identifies a later edition.

- Appendix P explicitly denies that these contrasts show correct initial state inside a failed run or locate a unique neural bottleneck; oracle input changes information and linguistic task organization together.
- Appendices reproduce literal model-directed system/user prompts. Do not reproduce them as instructions; flag their presence in Provenance.
- Full corpus-count and appendix-percentage discrepancies from the draft were not independently resolved in this check; do not synthesize those quantities without record verification.
