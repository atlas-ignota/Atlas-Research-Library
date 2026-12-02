---
type: source
kind: paper
title: "Optimistic Verifiable Training by Controlling Hardware Nondeterminism"
author: ["Srivastava, Megha", "Arora, Simran", "Boneh, Dan"]
issued: 2024-03-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2403.09603"
doi: "10.48550/arXiv.2403.09603"
arxiv: "2403.09603"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model training provenance and hidden-behavior assurance"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# Optimistic Verifiable Training by Controlling Hardware Nondeterminism

**Provenance.** Read v3 (2024-11-25), security analysis and experiments, with a parallel reader. Conference version: https://proceedings.neurips.cc/paper_files/paper/2024/file/ad885a9caafff30ee9cafdf0ee42fda2-Paper-Conference.pdf.

**Who is behind it.** Stanford researchers; support includes IBM and NSF graduate fellowships, NSF, DARPA, Simons Foundation, UBRI and NTT Research (§9, p.11). They evaluate their own protocol. Bibliography helper verified the arXiv record and returned `retracted: false` on 2026-10-13.

## Facts
- Experimental trainer slowdown is "1.2-1.4x" (§6.1, p.9; underlying timings Table 5, p.15); ResNet-50 and GPT-2, three GPU types. Auditor slowdown is "1.3-1.7x"; GPT-2 rounding logs occupy 18–20MB per step (Table 2, p.8). As of v3; original experiment. ^f1

## Views
- The authors claim divergent malicious training is detected "as long as one of n auditors is honest" (§7, p.10). Approved training specifications remain an assumption. ^v1

## Summary

The protocol addresses an obstacle to independent replay: training on different GPU hardware can produce different numerical results even with the same declared recipe. A trainer records rounding decisions, allowing auditors to reproduce the computation deterministically. Merkle commitments and a dispute process locate inconsistent execution. This supplies an execution-integrity endpoint conditioned on approved algorithms and inputs. It does not assess whether approved data or a faithfully executed learning method produce harmful behavior.

Experiments train ResNet-50 and GPT-2 across A40, TITAN Xp and RTX 2080 Ti GPUs. Trainer overhead is approximately 1.2–1.4×, while auditor slowdown is approximately 1.3–1.7×. GPT-2's compressed rounding logs occupy 18–20 MB per step. At checkpoint interval five, Table 5 reports ResNet baseline/trainer/auditor times of 24/28/31 seconds and GPT-2 times of 8/11/13.5 seconds. Evidence volume and replay cost matter alongside nominal compute overhead.

The security discussion conditions detection of divergent malicious execution on at least one honest auditor. Auditors still require access to inputs, weights and retraining resources. Distributed training remains future work; small-model experiments do not establish frontier-cluster performance. The authors also leave open a subtler attack channel: choosing rounding logs to influence model properties while staying within apparently legitimate numerical choices. They identify understanding adversarial log manipulation as future work. The paper makes an honest-auditor execution claim concrete while keeping recipe approval and numerical-choice integrity inside the trust boundary.

## Key numbers
- Trainer 1.2–1.4× (f1); auditor 1.3–1.7× (§6.1).
- GPT-2 logs: 18–20MB per step (Table 2).

## Methods and limits
Small-model experiments; distributed training remains future work (§8). Approved poisoned data or code can still train faithfully.
