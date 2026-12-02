---
type: source
kind: paper
title: "An Efficient Private GPT Never Autoregressively Decodes"
author: ["Li, Zhengyi","Guan, Yue","Yang, Kang","Feng, Yu","Liu, Ning","Yu, Yu","Leng, Jingwen","Guo, Minyi"]
issued: 2025-05-21
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.15252"
arxiv: "2505.15252"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# An Efficient Private GPT Never Autoregressively Decodes

**Provenance.** Imported the dot's draft and checked arXiv v1: abstract, threat model, framework and experimental sections. The arXiv record says accepted at ICML 2025; substantive checking uses this preprint, not a separately inspected proceedings edition.

**Who is behind it.** Shanghai Jiao Tong University, Shanghai Qizhi Institute and State Key Laboratory of Cryptology researchers evaluate their own design. Acknowledgments identify National Natural Science Foundation of China grants 62222210, 62125204 and 92270201, and Shanghai Qi Zhi Institute Innovation Program SQZ202316. Independent replication was not checked.

## Facts

- The framework protects client input and server weights under the "semi-honest threat model" (section 2.1): a corrupted party still follows the protocol. Public-model proposals are checked through private-model secure computation (section 4.1). As of 2025-05-21; original framework specification, using prior secure-inference primitives rather than a new empirical security demonstration. ^f1
- Tests used "two nodes with 64 vCPUs and 128 GB memory" (section 5.1). Simulated LAN bandwidth/one-way delay were 1 Gbps/10 ms; WAN was 400 Mbps/40 ms. Three public/private model pairings were tested on four tasks; the baseline combines Nimbus linear and BumbleBee nonlinear protocols in SecretFlow-SPU. As of 2025-05-21; original author-reported experimental setup. ^f2
- The reported decoding speedup is 2.1-6.0 times standard secure decoding across the tested tasks/settings, with the "proper draft length" selected for best speedup (section 5.3; Figure 5 discussion). The tested draft lengths were 4, 8 and 16 tokens. As of 2025-05-21; original author-reported result, checked in prose rather than independently digitized from plots. ^f3

## Views

- Li and colleagues argue that public proposals plus secure verification preserve the private model's output distribution. They explicitly omit empirical accuracy/perplexity analysis on that basis (opening of section 5). This is a protocol correctness claim; its proof and implementation were not audited here. ^v1

## Summary

POST moves cheap token proposal generation to a public client-side model and reserves secure computation for checking several proposals together. It exploits a measured property of the tested cryptographic stacks: forwarding a few tokens together adds less latency than performing separate secure forwards. The client can therefore amortize expensive communication and cryptographic work over multiple accepted tokens. Secure speculative sampling and knowledge distillation improve proposal acceptance without, the authors argue, changing the private model's output distribution.

The measured 2.1-6.0 times gain concerns decoding relative to the authors' standard secure-decoding baseline, with selected draft length (section 5.3). It is not a comparison with ordinary plaintext serving or a guarantee for other network conditions and models. The three pairings and four tasks, simulated networks and two CPU nodes delimit the performance evidence (section 5.1). Proposal acceptance matters, so model alignment has an offline cost and a role in the reported improvement.

The work is useful for estimating protected-serving costs. Its semi-honest model does not test a host that deliberately deviates from the protocol, operational weight theft, or an agent trying to bypass controls. Output-distribution preservation is asserted through the protocol analysis, while a separate downstream accuracy experiment is omitted.

## Key numbers

- Decoding speedup: 2.1-6.0 times; selected draft lengths 4/8/16 tokens (section 5.3; f3).
- Two nodes with 64 vCPUs and 128 GB memory; two simulated network settings, three model pairings and four tasks (section 5.1; f2).

## Methods and limits

- Read the primary HTML passages supporting f1-f3 and checked the licence; no plots were independently transcribed. Cryptographic proofs, code, distillation artifacts and executions were not audited or replicated.
