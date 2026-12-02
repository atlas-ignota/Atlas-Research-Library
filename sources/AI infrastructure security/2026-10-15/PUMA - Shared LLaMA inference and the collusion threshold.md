---
type: source
kind: paper
title: "PUMA: Secure Inference of LLaMA-7B in Five Minutes"
author: ["Dong, Ye", "Lu, Wen-jie", "Zheng, Yancheng", "Wu, Haoqi", "Zhao, Derun", "Tan, Jin", "Huang, Zhicong", "Hong, Cheng", "Wei, Tao", "Chen, Wenguang"]
issued: 2023-07-24
publisher: "arXiv"
link: "http://arxiv.org/abs/2307.12533"
doi: "10.1051/sands/2025014"
arxiv: "2307.12533"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
edition: "arXiv v3, September 26, 2023; final 2025 journal text not retrieved"
---

# PUMA: Secure Inference of LLaMA-7B in Five Minutes

## Provenance
Read arXiv v3 introduction, sharing/threat model, system design, experiments and LLaMA appendix; protocol formulas skimmed rather than independently verified. Found through parallel reading of MPC alternatives to decrypting weights in one country. Both arXiv and DOI bibliographies were checked with bib. The [2025 Security and Safety version](https://doi.org/10.1051/sands/2025014) is the same work, adds Jianying Zhou to the byline, and is CC BY 4.0, but its OA PDF returned HTTP 403. Metadata above describes the arXiv work actually read; the journal author/date fields are not silently substituted. The older v1 timings differ from v3 and are not used.

## Who is behind it
The arXiv v3 byline lists Ant Group affiliations for all ten authors. They develop and evaluate their own protocols in Alibaba Cloud. This is a cryptographic-systems paper, not certification or a hostile-state trial.

## Facts
- Inference uses "2-out-of-3 Replicated Secret Sharing" (§3.3). Each party gets two of three additive components; any two parties collectively possess all components. As of v3, September 2023; original protocol definition, with the reconstruction consequence derived directly from it. ^f1
- Security assumes a "semi-honest adversary" corrupting at most one of three computing parties (§3.3, Threat Model). It excludes inference-output attacks. As of v3; original explicit assumptions. ^f2
- Table 6's eight-input-token, one-output-token LLaMA-7B experiment takes 200.473 seconds and communicates 1.794 GB; authors describe "reasonable costs" (§5.4). As of v3; original reported benchmark, not independently reproduced. ^f3
- The large-model experiment used three machines, each with "128 threads and 1TB RAM" and 0.1 ms round-trip time (§5.4). The text calls bandwidth 20GB without an unambiguous rate unit. As of v3; original test configuration. ^f4

## Views
- The authors see their approximation-based nonlinear protocols as a practical advance in transformer MPC; their illustrative longer generation matches the plaintext token sequence (Appendix B). That example is not a general accuracy or extraction-resistance guarantee. ^v1
- Library inference: share-preserving inference can avoid concentrating complete weights in the host country, conditional on independently controlled compute parties. One dissenting country is not automatically a durable veto: the other two can reconstruct under this sharing arrangement. A malicious state that controls protocol behavior also exceeds the paper's passive-adversary claim. ^v2

## Summary
PUMA computes transformer operations on replicated shares rather than reconstructing the entire model at one worker. Its central engineering problem is efficient nonlinear functions such as softmax and activation functions. The v3 LLaMA experiment demonstrates this route at seven billion parameters with short prompts, substantial memory and very low latency between machines.

This is stronger custody separation than distributing encrypted weights and later decrypting them on one country's cluster. Its guarantees nevertheless depend on the corruption threshold and on parties following the protocol. Two cooperating participants already have sufficient information to reconstruct; the performance experiment does not measure malicious shutdown enforcement, geographically independent training or host-state seizure.

## Key numbers
- LLaMA-7B, input 8/output 1: 200.473 s; 1.794 GB (Table 6, v3).
- Three machines ×128 threads/1 TB; RTT 0.1 ms (§5.4). Other model experiments use a different configuration (§5.1).
- At most one passive corruption among three parties (§3.3).

## Methods and limits
Reported benchmarks and protocol assumptions, not artifact replication. Initial sharing, all checkpoints and any export/recovery route would need equivalent custody to support an international project's lifetime guarantee. No frontier-scale pretraining, sovereign-seizure or measured refusal experiment is supplied. This historical experiment is not a current upper bound on MPC model size or speed.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from Escher’s dot draft (PUMA 2023 - Secret-Shared Inference and Non-Collusion Limits.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2307.12533v3); remaining draft material was retained under the two-fact import rule, without independent replication.

### Facts

- Authors report LLaMA-7B taking 200.473 seconds for one token from eight input tokens (Table 6; §5.4: "one token"). Three servers each had 128 threads and 1 TB RAM; round-trip latency was 0.1 ms. Reported "20GB bandwidth" lacks a rate unit. As of 2026-10-15; original source account/analysis. ^c1i20261015f1
- Weights and intermediates remain 2-out-of-3 secret-shared between layers (§4.1: "key invariant"). Threat model allows at most one corrupted, semi-honest computing party that must "follow the protocol specifications" (§3.3). As of 2026-10-15; original source account/analysis. ^c1i20261015f2
- LLaMA quality evidence is one fixed-randomness example matching over twenty tokens (Appendix B: "same tokens"), not benchmark-wide equivalence. As of 2026-10-15; original source account/analysis. ^c1i20261015f3

### Views

Authors propose multiparty computation for private inference (§1). This demonstrates shared computation, but not protection against malicious state seizure, cross-party collusion or revocation of inference authority. ^c1i20261015v1

### Methods and limits

Self-run prototype; timing inclusions/repetitions unspecified. Separate BERT/GPT2 benchmarks do not validate LLaMA generally. Output-based attacks are explicitly outside scope (§3.3). Low-latency tests are not international deployment.
