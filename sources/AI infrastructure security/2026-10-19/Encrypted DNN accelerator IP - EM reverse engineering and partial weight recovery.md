---
type: "source"
kind: "paper"
title: "Side-Channel-Assisted Reverse-Engineering of Encrypted DNN Hardware Accelerator IP and Attack Surface Exploration"
author: ["Gongye, Cheng","Luo, Yukui","Xu, Xiaolin","Fei, Yunsi"]
issued: "2024-05-19"
publisher: "2024 IEEE Symposium on Security and Privacy (SP)"
link: "https://doi.org/10.1109/SP54263.2024.00001"
doi: "10.1109/sp54263.2024.00001"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Physical side channels against neural-network accelerators"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Side-Channel-Assisted Reverse-Engineering of Encrypted DNN Hardware Accelerator IP and Attack Surface Exploration

**Provenance.** Primary S&P 2024 paper, pp.4678–4695, traced backward from TPUXtract. Read §§2.5,4.1,6.2,7–8 in the publisher PDF through a delegated reader. The IEEE stamp page initially returned an iframe wrapper; following its [actual PDF URL](https://ieeexplore.ieee.org/stampPDF/getPDF.jsp?tp=&arnumber=10646839&ref=) returned the checked paper. DOI metadata verified. No full text retained: publisher notice says "Authorized licensed use limited to: IEEE Xplore." (page footer). The policy URL supplied by bib is not a reuse licence.

**Who is behind it.** Four Northeastern University researchers reporting their own reverse engineering and EM attacks. They acknowledge NSF CNS-2212010, CNS-1916762, SaTC-1929300 and CNS-2153690. The paper recounts AMD-Xilinx's response; the vendor's original response was not independently read here.

## Facts

- The tested commercial encrypted accelerator IP runs on an "Ultra96-v2" (§4.1, p.4681): a Zynq ZU3EG FPGA with Xilinx DPU B1600 and PYNQ 2.6. As of May 2024; original experiment. Chip-surface EM probing uses amplification and 10 GS/s scope acquisition. It is a commercial FPGA accelerator design, not a Google TPU or data-centre GPU. ^f1
- The setup uses a "write-back signal" for triggering because generic EM alignment was inadequate (§4.1, pp.4681–4682; same experimental platform as f1). As of publication; original access requirement. The reverse-engineering phase also assumes vendor-tool/schematic access and chosen compiled models; the parameter attack uses sparse chosen inputs. These capabilities exceed passive proximity alone. ^f2
- The architecture-configuration benchmark reports "92.88%" overall (§7.1, p.4688). As of publication; original result for the compute-intensive convolution/dense configurations considered. It is not a recovered weight fraction or evidence that every complete model in the Xilinx ModelZoo was stolen. ^f3
- Parameter tests include a "one-output-channel" convolution with a "3x3 kernel" (§7.2.2, p.4689); the first pair of weight guesses reaches correct rank zero after "40K EM traces" (same section). As of publication; original partial-weight experiment using jointly guessed 8-bit values. It does not establish a complete large-model extraction. ^f4
- Wider parameter extraction "exceeds our current computation capacity" (§7.2.4, p.4690). As of publication; original limit: more simultaneous unknown weights cause the hypothesis space to grow; deeper-layer selected-input construction also needs solver work and is not guaranteed for every case. ^f5

## Views

- Gongye and colleagues propose restricting schematic/DSP-configuration exposure, obfuscating scheduling and encrypting the model ELF to prevent modifications needed for reverse engineering (§8, pp.4690–4691). These are recommendations, without measured protection/overhead results. Their vendor-response account should be attributed to the paper rather than treated as independently corroborated vendor policy. ^v1

## Summary

This study is important because its target is a real encrypted accelerator IP block, the AMD-Xilinx DPU, rather than a wholly transparent toy circuit. The authors combine information from vendor implementation tools with controlled model deployment and EM measurements to infer scheduling/dataflow and then explore model architecture and numerical-parameter extraction.

Its stages have different access assumptions. Reverse engineering uses compiled chosen workloads and information exposed by the design flow. Physical experiments probe the FPGA surface and rely on an AXI write-back signal for alignment when generic triggering is inadequate. Later weight attacks exploit sparse selected inputs and prior knowledge of the recovered schedule. Consequently, black-box accelerator IP does not mean a passive observer can perform every step merely by standing nearby.

The reported 92.88% is an architecture-configuration prediction result, not numerical-weight recovery. The numerical attack demonstrates small single-channel convolution cases: it jointly guesses a pair of weights and reports correct rank after forty thousand EM measurements. Follow-on kernel recovery and second-layer input construction are explored, but wider channel parallelism sharply enlarges the required hypothesis space and exceeds available computation in the stated extension. The source does not demonstrate copying a complete large vision model.

Proposed defenses restrict exposed implementation information or model modification and obfuscate scheduling. They remain proposals. This work strengthens the evidence that commercial accelerator encapsulation/encrypted IP alone does not remove physical leakage, while preserving the distinction between a commercial FPGA core and a production data-centre accelerator.

## Key numbers

- 92.88% configuration prediction (§7.1, p.4688; not a weight denominator).
- Forty thousand EM traces for a selected jointly guessed weight pair (§7.2.2, p.4689).

## Methods and limits

Chosen model deployment, design-tool information, AXI triggering, near-field EM and sparse chosen inputs. Tiny kernels/selected channels, solver-assisted deeper inputs and expensive joint guesses. No complete large-model extraction or data-centre accelerator test. Numeric claims above are from prose; no full-model denominator inferred from flattened appendix tables.
