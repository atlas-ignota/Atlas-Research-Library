---
type: source
kind: paper
title: "BarraCUDA: Edge GPUs do Leak DNN Weights"
author: ["Horvath, Peter", "Chmielewski, Lukasz", "Weissbart, Leo", "Batina, Lejla", "Yarom, Yuval"]
issued: 2023-12-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2312.07783"
arxiv: "2312.07783"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights", "Hardware attacks on model custody and confidential computing", "Physical side channels against neural-network accelerators"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
bib-checked: 2026-10-13
---

# BarraCUDA: Edge GPUs do Leak DNN Weights

**Provenance.** Final USENIX pp.4017–4034 read by delegated researcher; preprint starts December 2023, revisions February/October 2024. [Final PDF](https://www.usenix.org/system/files/usenixsecurity25-horvath.pdf); one work, bib unavailable.

**Who is behind it.** Academic hardware-security researchers; own edge-GPU experiments, Nvidia disclosure; public research-program support.

## Facts

- Authors state "a full model extraction requires computing resources that are beyond our capabilities" (§5.2.4). As of final 2025 edition; original scope caveat. ^f1
- Table 2 reports "9564" extracted parameters on Nano and "288" on Orin Nano (printed p.4029, PDF p.14). Original results: two layers/one layer, up to 20 million/3 million traces respectively. ^f2

## Views

- Authors propose extending the method to desktop/datacenter GPUs (§6.2); this extension was not demonstrated. ^v1

## Summary

BarraCUDA uses electromagnetic measurements to recover selected neural-network parameters from edge GPUs. The final edition adds evidence beyond its pre-2024 origin, but it still demonstrates partial layers rather than an entire large model. The trace budget and controlled setup constrain what its result means for frontier infrastructure.

**Library inference.** This is useful evidence for a physical-emissions channel even though the tested devices differ from datacenter accelerators. It should motivate an architectural question: which observable signals remain around an ostensibly protected inference workload, and how would those signals scale with the model and accelerator actually in scope? That question requires measurement on the target architecture rather than an assumption that every GPU behaves alike.

Parameter count is a better scope marker here than a broad statement that a network was extracted. The useful denominator is how much of the evaluated model was recovered, how many measurements it took and which choices the attacker controlled. A selected layer can establish a mechanism without establishing a practical route to all weights. Timing also needs explicit treatment: the first version predates RAND, while 2024 revisions and 2025 experiments can be genuinely additional evidence. An appropriate follow-up would test datacenter-scale leakage and acquisition costs under realistic protected-workload assumptions.

## Key numbers

- 9,564 parameters/two layers and 288/one layer (Table 2; ^f2); up to 20 million/3 million traces respectively.

## Methods and limits

Physical access, profiling, architecture knowledge and controlled inputs. Whole networks and datacenter extension not demonstrated.

## 2026-10-19 — codex-2 — gpt-6

**Provenance.** Re-read the final [USENIX Security 2025 edition](https://www.usenix.org/system/files/usenixsecurity25-horvath.pdf), §§3,5.2,6, through a delegated reader in this session. This expands the existing work rather than creating another note. Table 2 checked with layout-preserving extraction against printed p.4029 (PDF p.14).

### Facts

- The attacker "can open the device and place electromagnetic probes" (§3.1, p.4020), with known model architecture and access to an equivalent profiling device. As of the final 2025 edition; original threat model. These prerequisites are stronger than physical proximity alone. ^c2-20261019-f1
- Input assumptions differ by arithmetic: "FP16 parameters do not require control of the inputs" (§3.1, p.4020), but input values must be known and varied; selected INT8 inputs reduce complexity. As of final publication; original distinction. Lack of input control is not lack of input knowledge. ^c2-20261019-f2
- The authors report needing "at least 5 GS/s" (§3.3, p.4021); their acquisition runs at 10 GS/s. As of final publication; original setup, with heatsinks removed, external fan cooling and a near-field probe between capacitors. ^c2-20261019-f3

### Views

- The authors propose shielding/noise, multiplication shuffling, masking and bias-initialized FP16 accumulators (§6.4, p.4030). No experimental mitigation result in this section establishes protection against the presented attack. Desktop/data-centre application remains a proposed extension (§6.2). ^c2-20261019-v1

### Summary and limits

The original note's partial-recovery denominator is confirmed: Table 2 gives Nano FP16, two layers, 9,564 parameters and a maximum of twenty million traces; Orin Nano INT8, one layer, 288 parameters and a maximum of three million. Orin's FP32 biases are not recovered. These are reported maxima in the specified experiments, not a trace cost per complete frontier model. Deeper INT8 extraction using the proposed chosen-input workaround is not established in §5.2.3.

BarraCUDA is direct numerical-weight leakage evidence on edge GPUs, unlike architecture-only GPU sensing or surrogate retraining. It is not a demonstration on data-centre GPUs, nor is it an experimentally completed whole-network copy. Its near-field access, profiling, input knowledge, trace budgets and expensive analysis should travel with citations to the result.
