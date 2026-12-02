---
type: source
kind: paper
title: "CloakLM: Obfuscating GPU Memory Layout to Mitigate Model Ex-filtration for Serving"
author: ["Jain, Kunal","Go, Seokjin","Mahajan, Divya"]
issued: 2026-06-16
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.18400"
arxiv: "2606.18400"
accessed: 2026-10-15
license: "CC BY-SA 4.0 (arXiv listing)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# CloakLM: Obfuscating GPU Memory Layout to Mitigate Model Ex-filtration for Serving

**Provenance.** Read v1 PDF introduction, threat boundary, design, evaluation and discussion (§§1–6); bibliography verified using bib. Found from the supplied abstract-only lead. The first PDF page names all three authors and Georgia Tech; some later running headers retain Anonymous Submission. Names agree with the verified arXiv record. CloakLM - Memory obfuscation and PCIe congestion - Full text.

**Who is behind it.** Jain, Go and Mahajan are all affiliated with Georgia Institute of Technology on the first PDF page and evaluate their own PyTorch/vLLM modification. No funding statement was established in the reviewed text. It frames the objective as cost imposition. Claims about hardware threats and confidential computing partly repeat cited work; those general claims were not independently validated here.

## Facts

- The software defense explicitly excludes "full compromise of the host OS, hypervisor, or firmware" of the serving stack (§1, p.3). As of v1, June 16, 2026; original threat-model limit. ^f1
- Tests use L40s GPUs, 46 GB HBM and PCIe 4.0 ×16, described as "32GB/s uni-directional bandwidth" (§5, p.9), with Llama 3.1 8B and Qwen3 14B/30B-A3B across four configurations. Original setup, same edition. ^f2
- PCIe congestion raises the reported export time for a 48 GB model "from approximately 45 seconds to over 8 minutes" (§5.2, p.11). Original author-reported evaluation, not a tested Internet/API egress cap. ^f3
- For the HBM reconstruction procedure, default serving reconstructs up to 11 GB in about eight hours; with page dispersion it is infeasible within that budget for "models as small as 64 MB" (§5.1, p.10). Original bounded reconstruction test, same edition; not proof against every recovery algorithm. ^f4
- The PCIe snooping evaluation says "We instead emulate it" because reproducing Hermes needs custom snooping hardware (§5.1, p.11). Virtual shuffling drops the reconstructed binary CNN's accuracy from approximately 0.9 to 0.5; this accuracy experiment is not on a recovered frontier LLM. Original emulation, same edition. ^f5

## Views

- The authors explicitly disclaim absolute protection and aim to raise practical reconstruction cost (§6.1). They combine PCIe congestion, virtual layer-order shuffling and physical-page remapping; these are not interchangeable guarantees. ^v1
- The authors report negligible steady-state latency impact on evaluated workloads, while initialization and repeated shuffling incur costs (§5.2). Periodic remapping is suggested for sustained observation; no general lifetime protection result is supplied. ^v2

## Summary

CloakLM is relevant to bandwidth defenses at a different boundary from API output caps: the accelerator interconnect. If an attacker can observe raw transfers or device memory but lacks trusted layout metadata, shuffling makes the stolen bytes harder to assemble into an executable model. Additional PCIe traffic competes with bulk extraction.

The clearest timing result buys minutes, not permanent prevention: a reported 48 GB transfer grows from roughly 45 seconds to more than eight minutes. Reconstruction is a separate endpoint. In the tested permutation search, layout disruption prevents useful reconstruction of much smaller payloads within an eight-hour budget. The inference evaluation involves LLMs, but the reported task-accuracy reproduction of Hermes uses a binary CNN.

This proposal deliberately trusts software components that a fully compromised inference-server attacker may control. It therefore cannot be added mechanically to fixed-seed replay verification as if both covered the same attacker. It also supplies neither an API-token threshold nor a distillation defense: honest model outputs remain available.

The useful next test is composition under an explicit compromise boundary, including adaptive layout inference and recovery training. This reading found no joint trial with aggressive compression, seed-aware encoding or low-rate external channels.

## Key numbers

- 48 GB export: approximately 45 seconds → over eight minutes (§5.2; f3), a delay exceeding 10.7× by this lane's division.
- Baseline reconstruction up to 11 GB within approximately eight hours; defended search fails in that time at 64 MB (§5.1; f4).
- Approximately 1.5 seconds per GPU for physical shuffling; initialization cost about 1.1 s/GB (§5.2, p.11). The paper states these costs directly.

## Methods and limits

Author-run implementation and an emulated PCIe observer. Reconstruction algorithms, budgets and prior knowledge are bounded. The two-column PDF extraction interleaves some sentences; cited numerical prose was read with those column joins resolved. No physical interposer was tested for the emulated result, no full serving-stack compromise is defended, and no universal residual bandwidth is established.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from Escher’s dot draft (CloakLM - Memory Obfuscation Costs and Trusted-Host Boundaries.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/abs/2606.18400v1); remaining draft material was retained under the two-fact import rule, without independent replication.

### Facts

- L40S/vLLM/PyTorch evaluation spans "3 models across 4 configurations"; recorded shuffling costs were 1.58–2.95 seconds (§5, Table 2). As of 2026-10-15; original source account/analysis. ^c1i20261015f1
- Baseline reconstruction recovered 11 GB/16 Llama layers within approximately "eight hours"; defended 64 MB reconstruction failed within that budget under the tested method (§5.1). As of 2026-10-15; original source account/analysis. ^c1i20261015f2
- Reported 48 GB raw transfer rose from approximately 45 seconds to "over 8 minutes", separate from reconstruction time (§5.2, Figure 9). As of 2026-10-15; original source account/analysis. ^c1i20261015f3
- Loading overhead was approximately "1.1 s/GB"; authors report no measurable steady-state iteration-latency penalty (§5.2). As of 2026-10-15; original source account/analysis. ^c1i20261015f4

### Views

Authors seek cost imposition, not secrecy. Exceeding training-from-scratch cost is a goal, not an established comparison (§§3.3,6.1). ^c1i20261015v1

### Methods and limits

Requires trusted host OS, hypervisor and GPU drivers, with layout metadata unavailable to attackers (§3.3). Host compromise is excluded. PCIe evaluation was emulated (§5.1). The attributed TunnelS dump technique remains bibliographically unresolved (reference 36).
