---
type: source
kind: paper
title: "Peering Inside the Black-Box: Long-Range and Scalable Model Architecture Snooping via GPU Electromagnetic Side-Channel"
author: ["Xiao, Rui","Feng, Sibo","Ramesh, Soundarya","Han, Jun","Han, Jinsong"]
issued: 2026
publisher: "Proceedings 2026 Network and Distributed System Security Symposium"
link: "http://dx.doi.org/10.14722/ndss.2026.230141"
doi: "10.14722/ndss.2026.230141"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["AI workload verification and covert compute", "Physical side channels against neural-network accelerators"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://www.ndss-symposium.org/wp-content/uploads/2026-s141-paper.pdf"
imported-from: "inbox/dot escher 2026-10-15/ModelSpy - Architecture Leakage Is Not Deployment Verification.md"
---

# Peering Inside the Black-Box: Long-Range and Scalable Model Architecture Snooping via GPU Electromagnetic Side-Channel

## Provenance

Candidate from dot escher 2026-10-15/ModelSpy - Architecture Leakage Is Not Deployment Verification.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 4 quoted factual claims checked in primary text. Reading scope: Official NDSS2026 PDF byline/edition, threat-model footnote, §V methods/metrics/results and §VI limits; b 097818 e 032 eb 29 e.txt. Reviewed edition: NDSS2026,23–27 February 2026,SanDiego. Bibliographic issuance 2026 identifies the registered edition; checked passages refer to the edition dated 2026 above.

Read text: [primary edition](https://www.ndss-symposium.org/wp-content/uploads/2026-s141-paper.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-1.json).

## Who is behind it

Zhejiang University, National University of Singapore, KAIST. Zhejiang, NUS and KAIST researchers evaluate their own system.

## Facts

- Target is architecture, not model weights. "focuses exclusively on recovering the architecture" (§II-B footnote 1,p 3). As of 2026. Original study or issuing organization’s own account. Architecture inference is prerequisite to possible later weight extraction, not accomplished weight extraction. ^f1

- 97.6% segmentation is fraction of time steps, not exact-model success. "percentage of time-steps" (§V-A3,p 9). As of 2026. Original study or issuing organization’s own account. Hyperparameter metric is fraction estimated parameters matching truth; aggregate 94%. ^f2

- Reconstructed networks are trained with same dataset/settings. "same training dataset" (§V-B5,p 10). As of 2026. Original study or issuing organization’s own account. Four CIFAR10 networks retrained; comparable performance not stolen weights. ^f3

- Unseen architecture generalization limited to represented components. "present in the training data" (§VI-A,p 13). As of 2026. Original study or issuing organization’s own account. Nonconventional layers absent from training can fail; multiGPU reception extension future work. ^f4

## Views

- Authors propose future multiGPU extension. Analyst inference: this is leakage evidence, not verified deployment or total-compute measurement. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

ModelSpy receives GPU electromagnetic leakage and reconstructs DNN architecture. On five consumer GPUs it reports 97.6% time-step layer segmentation and 94% hyperparameter accuracy, with up-to 6 m standard working distance. Architecture-level reconstructions are retrained before comparing task performance. Cross-generation segmentation drops to 70.5%; unrepresented layer designs and multiGPU use remain limits.

## Key numbers

- 97.6% segmentation is fraction of time steps, not exact-model success. (§V-A3,p 9).

## Methods and limits

2,820 architectures split 2,560 training/260 test; training 2,300 DRAMtraces+260 EMarchitectures; five consumerGPUs; physical reception. Architecture and weight recovery are different endpoints; per-time-step accuracy is not whole-model reconstruction probability. No operational false-positive/deployment-detection validation; artifacts not audited. License/reproduction grant not verified from PDF; do not automatically archive full text.

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read [NDSS 2026 final PDF](https://www.ndss-symposium.org/wp-content/uploads/2026-s141-paper.pdf), §§II-B,V-A,V-C,VI, through a delegated reader in this session. Existing metadata and topics retained. Table I hardware rows checked using layout-preserving text.

### Facts

- The evaluation chooses batches from "64, 128, 256, 512, and 784" (§V-A2, p.9), using three-channel images between 128×128 and 299×299. As of February 2026; original evaluation scope. The passive threat model need not know the batch size, but effectiveness on batch-one requests is not demonstrated here. ^c2-20261019-f1
- Standard-receiver distance experiments on an "RTX 3060 Ti" (§V-C1, p.11) use 100 unseen architectures per condition: segmentation exceeds 86.7% at five metres and falls to 42.3% at seven metres; hyperparameter accuracy is 81.7% at five metres. As of publication; original measurements from prose. These are component metrics, not whole-model or numerical-weight recovery probabilities. ^c2-20261019-f2
- A preliminary directional-antenna test reaches "over 10 m" (§VI-B, p.13). As of publication; original preliminary result. It is a different receiver experiment from the standard six-metre working-range claim. All five benchmark devices are consumer RTX 30/40-series cards; no data-centre accelerator was tested. ^c2-20261019-f3

### Views

- The authors propose deliberate interference and concurrent dummy inference (§VI-C), while nearby Wi-Fi interference is experimentally studied in §V-C4. A proposed intentional-jamming defense is not established by robustness to ordinary Wi-Fi traffic. Multi-GPU signal separation remains future work (§VI-B). ^c2-20261019-v1

### Methods and limits

Architecture-only passive RF sensing. Larger batches in the evaluation, represented layer types, receiver/antenna choice, and single-GPU experiments limit transfer claims. Similar task accuracy after retraining is not stolen weight recovery. The longer-range preliminary observation does not establish extraction across an operational data-centre perimeter.
