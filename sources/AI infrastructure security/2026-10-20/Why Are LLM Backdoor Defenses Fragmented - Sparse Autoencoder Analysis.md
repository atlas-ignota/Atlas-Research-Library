---
type: "source"
kind: "paper"
title: "Why Are LLM Backdoor Defenses Fragmented? A Feature-Level Explanation with Sparse Autoencoders"
author: ["Zeng, Yizhe","Niu, Chenxu","Zhang, Wei","Huang, Hao","Li, Yunpeng","Han, Dongxu","Du, Dan","Hong, Cheng","Xian, Hequn","Liu, Yuling"]
issued: "2026-08-31"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.30403"
arxiv: "2608.30403"
edition: "arXiv:2608.30403v1; original preprint"
original: "https://arxiv.org/html/2608.30403v1"
accessed: "2026-10-20"
license: "CC Zero"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Backdoor removal and behavioral recovery"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Why Are LLM Backdoor Defenses Fragmented? A Feature-Level Explanation with Sparse Autoencoders

**Provenance.** Imported from dot escher's Why Are LLM Backdoor Defenses Fragmented - Sparse Autoencoder Analysis.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected original v1 HTML main text and Appendix A setup; no figure/table audit. Import qualifications: Add explicitCCZerolicence verified inoriginalHTML. Omit detailed15.6%,90%,15.4%claims fromdraft absent aligned-table reading. Do not retain alleged missing sample-size/interval statements as exhaustive-method finding.

**Who is behind it.** Chinese Academy of Sciences/UCAS and other university/Ant Group affiliated authors evaluate their own SAE analysis and mitigation. Beijing High Innovation Plan funding is explicitly stated.

## Facts

- The study compares four defenses across Gemma-2-9B-IT, Llama-3.1-8B-Instruct and Qwen2.5-7B-Instruct, three datasets and dirty/clean-label settings. Exact excerpt: "we evaluate four representative defenses" (§4.1 experimentalsetup;AppendixA). As of 2026-08-31 v 1; Original author experimental design. ^f1
- Reported clamping results select the lowest ASR with minimal clean-accuracy degradation; authors say the method still needs selection/calibration and is not fully optimized for deployment. Exact excerpt: "we report the lowest ASR achieved under minimal CACC degradation" (§5.1 experimentalsetup;Limitations/DefenseScope). As of 2026-08-31 v 1; Original evaluation-selection and scope disclosure. ^f2

## Views

- Zeng et al.: Defense fragmentation is structural because dirty-label and clean-label attacks use different feature mixtures. Reasoning: SAEfeature decomposition and clamping experiments link different feature roles tobackdoorbehavior. Confidence/limits: Author mechanistic analysis across selected classification/safety settings; no universal robustness result. ^v1

## Summary

The authors use sparse autoencoders to compare clean and poisoned models under clean and triggered inputs. Four feature roles distinguish isolated dirty-label mechanisms from more mixed clean-label behavior. Experiments cover three 7–9B models, three datasets and four representative defenses. A reference-feature clamping intervention supports the proposed mechanism, but reported values are selected for low ASR with limited accuracy degradation and still require feature selection and calibration. The work explains selected transfer failures; it does not certify absence of backdoors or provide a deployment-ready universal defense.

## Key numbers

- The study compares four defenses across Gemma-2-9B-IT, Llama-3.1-8B-Instruct and Qwen2.5-7B-Instruct, three datasets and dirty/clean-label settings. (§4.1 experimentalsetup;AppendixA).

## Methods and limits

Metadata, licence, affiliations, abstract, section 4.1 setup, section 5.1 selection, defense scope and funding checked. Numeric tables not aligned; no artifacts or replication.

## Other versions and related editions

- https://arxiv.org/abs/2608.30403v1
