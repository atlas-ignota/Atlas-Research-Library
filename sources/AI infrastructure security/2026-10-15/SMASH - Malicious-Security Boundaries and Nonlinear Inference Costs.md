---
type: "source"
kind: "paper"
title: "SMASH: Scalable Maliciously Secure Hybrid Multi-party Computation Framework for Privacy-Preserving Large Language Models"
author: ["Lv, Yunlv","Zhang, Rui","Zhang, Zhiyuan","Wan, Ziyi","Zhang, Lanxue","Xue, Minhui","Li, Jiangtao","Cao, Yanan"]
issued: "2026-08"
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/usenixsecurity26-lv.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
container-title: "35th USENIX Security Symposium (USENIX Security 26)"
pages: "1927–1946"
isbn: "978-1-939133-58-8"
edition: "Final proceedings edition, 21 PDF pages including cover"
reviewed-url: "https://www.usenix.org/system/files/usenixsecurity26-lv.pdf"
---

# SMASH: Scalable Maliciously Secure Hybrid Multi-party Computation Framework for Privacy-Preserving Large Language Models

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read final proceedings, main text and selected appendix proofs; not independently verified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.usenix.org/system/files/usenixsecurity26-lv.pdf>).

## Who is behind it
System developers; Chinese national and Beijing research funding disclosed.

## Facts
- SMASH implements shared-input/model computation with "abort security" against malicious parties under dishonest-majority assumptions; Boolean/arithmetic conversions remain semi-honest (§§2–6; Ethics). As of 2026-10-15 reading; original source account. ^c2i1209-51-f1
- BERT-Base "Total Nonlinear Cost" was 651.9 seconds/1.5 GB in WAN, versus MP-SPDZ’s 12,106 seconds/1,613.5 GB locally: not full inference latency (§7.4, Table 6). As of 2026-10-15 reading; original source account. ^c2i1209-51-f2
- Qwen3-0.6B "GSM8K test set" accuracy was 55.16% versus 59.59% plaintext in thinking mode; timing tests measured primitives, not full deployment (§§7.1,7.5; Table 9). As of 2026-10-15 reading; original source account. ^c2i1209-51-f3

## Methods and limits
C++ implementation; 2–32-party microbenchmarks; 128-bit security; WAN 200 Mbps/100 ms RTT. Repetitions and GSM8K sample counts are unstated. Proofs assume discrete-logarithm/CPA security and ideal MPC functionalities. Accuracy used separate GPU hardware; benchmark comparisons mix implementation languages.

## Views
Authors advocate practical malicious protection (§8). Results support distributed confidentiality, bounded by approximations and conversion choices; abort security does not ensure availability. ^c2i1209-51-v1

## Summary

SMASH implements lookup-table and share-conversion protocols for maliciously secure distributed inference, while retaining semi-honest Boolean/arithmetic conversion variants. Its benchmarks show substantial reductions in the nonlinear component of Transformer costs, with communication and adversarial assumptions clearly affecting interpretation. A small Qwen accuracy experiment retains much of plaintext performance. The work supports distributed confidentiality as an engineering direction, but abort security does not supply availability, and component timing does not establish complete deployment latency.

## Key numbers

- BERT-Base nonlinear cost: SMASH WAN 651.9 s/1.5 GB versus MP-SPDZ local 12,106 s/1,613.5 GB (Table 6).
- Qwen3-0.6B thinking GSM8K accuracy 55.16% SMASH versus 59.59% plaintext (Table 9).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Ethics; §6, Theorems8–10 and §7.4, Table 6, p. 1937. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Omitted the static-adversary qualifier, which was not separately sampled. Retained the nonlinear-component scope of the timing comparison. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

