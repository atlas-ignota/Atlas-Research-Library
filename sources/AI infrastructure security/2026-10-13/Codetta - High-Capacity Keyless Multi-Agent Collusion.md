---
type: source
kind: paper
title: "Codetta: High-Capacity, Keyless, and Undetectable Multi-Agent Collusion"
author: ["Pang, Qi", "Smith, Virginia", "Zheng, Wenting"]
issued: 2026-09-24
publisher: "arXiv"
arxiv: "2609.28900"
link: "http://arxiv.org/abs/2609.28900"
retracted: false
bib: verified
license: "CC BY 4.0"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Steganographic collusion among AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
status: unreviewed
standing: noncanonical
---

# Codetta: High-Capacity, Keyless, and Undetectable Multi-Agent Collusion

**Provenance.** September 2026 cryptographic collusion protocol found by the parallel reader. Read [v1](https://arxiv.org/html/2609.28900v1), especially §§6–7, Tables 1/4 and security limitations.

**Who is behind it.** Qi Pang, Virginia Smith and Wenting Zheng at Carnegie Mellon University. Original human-designed protocol, proofs and experiments; not an observation of models independently scheming. Funding was not established in the reading.

## Facts

- Delivery succeeds across the benchmark: "Every cell recovered all 25 messages." (§7.2). Rate spans 0.0303–0.5685 payload bits/token across nine workload/model cells. Original measurement, as of 24 September 2026. ^f1
- Each message contains "1,024 payload bits" plus a 32-bit tag and "spans several responses" (§7.1). Original experimental unit, as of September 2026. ^f2
- Key-exchange trials run "replays the exchange algebraically" (§7.1): 100,000 sessions draw independent displacements from measured distributions rather than running 100,000 fresh model conversations. Original simulation method, as of September 2026. ^f3

## Views

- Pang and colleagues argue that passive plaintext monitoring cannot detect their distribution-preserving protocol under its sampling and cryptographic assumptions. They discuss active rewriting as a possible disruption, outside the proved passive-observer guarantee (§9). ^v1

## Summary

Codetta constructs covert communication when sender and receiver have different models and contexts. The sender controls sampling over its private-context model; the receiver uses a public draft model and visible transcript. An adaptive code recovers hidden payloads while preserving the sender's cover distribution under the paper's assumptions.

The protocol also bootstraps a shared secret without a preshared key. This still requires a compatible public protocol and considerable cover traffic. The keyless claim removes a secret-sharing prerequisite, not all prior agreement about implementation.

Payload delivery and key-exchange evidence use different experimental units. Payloads are genuinely recovered across sequences of model responses. Key-exchange failure estimates use algebraic replays calibrated by measured candidate-pool distributions. Neither establishes spontaneous collusion, arbitrary rewriting robustness, or a safe residual-egress allowance.

Library inference: the security result challenges a passive content-classification boundary under the stated protocol assumptions. It does not by itself defeat restrictions on generation control, independent inspection of encoder code, or every possible active transformation of legitimate messages. Those are distinct defenses needing their own evaluations. The large key-exchange footprint measures this implementation's bootstrap, not the minimum communication needed for a previously coordinated pair to act together. A one-bit trigger and a high-capacity channel are different control failure cases.

## Key numbers

- Nine cells: 25 messages each, 1,024 payload bits/message; 0.0303–0.5685 bits/token (Table 1).
- Key exchange: 128-bit pre-key; 256-bit session key; 1,280 carrier positions (§6.4/Table 4).
- 70,751–81,920 visible key-exchange tokens; largest one-sided 95% failure bound 0.0041 (Table 4).

## Methods and limits

Open-weight models and direct generation control; supplied draft/protocol; one H200; passive auditor. Key-exchange displacements are measured under eight session identifiers and resampled independently. Active editing is not empirically tested as a defence. Long bootstrap cost does not imply a one-bit coordination command needs a long message.
