---
type: source
kind: report
title: "An inference-only machine: an FPGA proof of concept"
author: ["Berkeley-AI-Risk (GitHub project)"]
publisher: "GitHub"
link: "https://github.com/Berkeley-AI-Risk/inference-only"
license: "Apache-2.0 for project-owned code and documentation; upstream model MIT"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI pause and restraint proposals","Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# An inference-only machine: an FPGA proof of concept

**Provenance.** Followed the demonstration link in §4.3 of [[The Feasibility of a Hardwired Pause of Frontier AI Training]]. Read repository README architecture, hardware measurements, proof scope and attribution; did not run hardware, inspect full RTL or reproduce proofs. Moving main-branch snapshot accessed October 15; commit API unavailable. No publication date shown.

**Who is behind it.** Repository under Berkeley-AI-Risk, with unnamed human project owner; no institutional endorsement inferred from that account name. README says custom implementation/documentation were produced by GPT 5.6 Sol and GPT 6 Astra under owner direction, with other model review. This is developer self-report, not independent certification.

## Facts

- A physical FPGA serves a fixed 5,354,496-parameter story model through APPEND, STEP and CLEAR. The assessment assumes configuration "permanently frozen" (opening explanation). Accessed October 15, 2026; original implementation report. ^f1
- Baseline measured continuation speed is "8.76 tokens per second after the first token" (What the demonstration does). Same access date; 128 generated tokens after one prompt token, excluding first-token latency. ^f2
- README states "no nation-state-resistant training-capacity rating has been certified" (In what sense is it inference-only?). Same access date; original limitation, despite scoped hardware-description proofs. ^f3

## Views

- The project argues a token-only hardware interface with authenticated weights can demonstrate the paper's AWIC approach. Arbitrary physical tampering, debug interfaces and access to internal multipliers require separate assessment. ^v1

## Summary

This is a concrete physical demonstration of restricted inference hardware, rather than a monitor added to a general GPU. The host supplies tokens and does not directly invoke matrix multiplication or update accepted weights. External model pages are authenticated against fixed digests.

It has baseline, cache-integrity-protected and experimental encrypted-memory configurations. The encrypted version uses public demonstration keys. Scoped proofs concern specified command/control behavior, not the complete implemented machine. FPGA reprogramming is excluded by assumption; physical modification and residual training-factor certification remain unresolved. It therefore advances architectural feasibility without certifying treaty-grade inference-only capacity.

## Key numbers

- 5,354,496 parameters; 8.76 streaming tokens/s, one-token prompt/128 continuation (README).
- Cached rates about 5.22–5.23 tokens/s with cache integrity and 4.27 with encrypted memory; different measurements from baseline streaming rate.

## Methods and limits

README/documentation evidence only; no independent board run. Vendor DDR timing signoff incomplete. Configuration hashes do not attest what another board is running; formal results are scoped. Token-interface conditional estimates are not measured training attacks.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance of addition.** Re-fetched README, INFERENCE-ONLY.md and TRAINING-CAPACITY.md from the primary repository. Read the capacity document's access assumptions, scenario table, multiplier analysis and reference-rating limitations. Did not run hardware, reproduce the calculator or audit RTL/placed circuitry. These are additional sections of the same work, not a second source note.

- The capacity document says "We have not demonstrated any way to train with this chip" (opening limitations). As accessed October 15, 2026; original project statement. The scenarios assuming internal multiplier access do not identify a feasible way to obtain it. ^f4
- Its quantitative ratios are "not certified residual training factors" (definition paragraph). Same access date; original project distinction. Token arithmetic, schedule-constrained operations, weight-check defeat and full multiplier access are different hypothetical scenarios, not an empirical interval. ^f5

**Additional key numbers and limits.** The baseline-only scenario table gives 100,362 operations/s for one token-encoded matrix channel, 250 million/s if all five dynamic multipliers become usable every cycle, and 3.8 billion/s if all 76 mapped multipliers become usable. None is a measured training rate; none is assigned to the K/V-protected or encrypted configuration. The nominal clock, useful MAC equivalence, operand/result access and scheduling are assumptions. A measured GPU/FPGA ratio is not established as either an upper or lower bound on the proposed peak licensed rating.

**Library assessment.** [[Starbleed - The Unpatchable Silicon]], [[JustSTART - RSA authentication bypass on UltraScale FPGAs]] and [[Silicon Heist - Internal configuration and JTAG escalation]] demonstrate why FPGA configuration and internal debug need independent scrutiny. They concern other vendors/families and do not establish a bypass of this Gowin board. [[QScheduler - Zeroth-order training on an INT8 inference NPU]] and [[MeZO - Fine-tuning language models with just forward passes]] show why defeating the mutable-weight gate would matter; [[Hailo-8L - Frozen-backbone on-device model adaptation]] requires exported features, and [[Black-Box Tuning for Language-Model-as-a-Service]] requires continuous input embeddings/logits. None is demonstrated through this prototype's three token operations.

