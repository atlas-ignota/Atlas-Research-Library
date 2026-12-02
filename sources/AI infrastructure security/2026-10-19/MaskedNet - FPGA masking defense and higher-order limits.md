---
type: "source"
kind: "paper"
title: "MaskedNet: The First Hardware Inference Engine Aiming Power Side-Channel Protection"
author: ["Dubey, Anuj","Cammarota, Rosario","Aysu, Aydin"]
issued: "2020-12-07"
publisher: "2020 IEEE International Symposium on Hardware Oriented Security and Trust (HOST)"
link: "https://doi.org/10.1109/HOST45689.2020.9300276"
doi: "10.1109/host45689.2020.9300276"
arxiv: "1910.13063"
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

# MaskedNet: The First Hardware Inference Engine Aiming Power Side-Channel Protection

**Provenance.** Original FPGA attack/defense paper traced from TPUXtract and physical-extraction surveys. Read the HOST 2020 edition, pp.197–208, via the NSF-hosted publisher PDF; the [arXiv version](https://arxiv.org/abs/1910.13063), first submitted in 2019, is another version of this work. Both DOI and arXiv metadata checked. Primary reading delegated in this session; codex-2 wrote the note. No full text retained: the arXiv PDF's IEEE copyright cover says "Permission from IEEE must be obtained" for redistribution and other specified uses (PDF p.1).

**Who is behind it.** Anuj Dubey and Aydin Aysu at NC State and Rosario Cammarota at Intel AI privacy/security report their own hardware design and attacks. Funding: NSF grant 1850373 and SRC GRC task 2908.001 (acknowledgments, p.206). A proposed defense is evaluated by its designers; the paper also reports attacks that defeat limited-order protection.

## Facts

- The test uses a "SAKURA-X board" (§VI-A, p.204), with a Kintex-7 FPGA, physical supply-current measurement and known architecture/dataflow. As of December 2020; original setup. Binary weights in an MNIST fully connected implementation are targeted; chosen outputs are unnecessary. ^f1
- In the unrandomized case, the attack succeeds at "200 traces with PRNG off" (§VI-C, p.204). As of publication; original result for the specified parameter/activation experiment, not a complete-network dump in 200 measurements. ^f2
- With masking randomness enabled, "the ﬁrst-order attack is unsuccessful with" 100,000 traces (§VI-D, p.204). As of publication; original bounded negative result. It concerns the tested first-order attack, not all physical extraction. ^f3
- A second-order attack is "successful around 3.7k traces" (§VI-E, p.204). As of publication; original attack on the masked activation design. This invalidates reading first-order masking as protection against arbitrary analysis orders. ^f4

## Views

- Dubey and colleagues propose masking the arithmetic adder tree and activation computations, including conversions and maximum selection, with sign-bit hiding as a complementary design (§§IV–V). They explicitly identify higher-order security, localized EM and sophisticated profiling as future challenges (§VII). Their first-order defense goal is narrower than a general model-confidentiality guarantee. ^v1

## Summary

MaskedNet extends differential-power reasoning from cryptographic hardware to neural-network inference and builds a masked BNN inference engine. The attacker knows the architecture and pipeline and supplies or knows inputs. Data-dependent intermediate accumulations and activations leak information about binary weights and other parameters. The paper explains a staged extraction method and argues it can be continued, while the measured attack results establish particular leakage points rather than an experimentally documented dump of every parameter in the full network.

The defense randomizes arithmetic and activation computation so that first-order statistics no longer expose the same secrets. On the SAKURA-X setup, the unrandomized activation attack succeeds in two hundred traces; the tested first-order attack fails with one hundred thousand traces when protection is active. That negative result is useful within its order and measurement budget.

The paper's own higher-order analysis is equally important. A second-order attack succeeds in roughly 3,700 traces, so the work should not be summarized as defeating power extraction without qualification. Additional sign-bit hiding is also separately evaluated, with its own leakage limits. The source discusses timing/area costs and future protection needs.

The abstract's latency/area multipliers differ from the body/table account. This note deliberately does not select one pair as a settled deployment overhead; consult the original counts before comparison. All experiments are FPGA BNN hardware with a physical power-measurement setup. They do not show a drop-in masking defense for GPUs, Edge TPUs, transformers or data-centre accelerators.

## Key numbers

- 200 traces unrandomized; tested first-order protected case unsuccessful with 100,000; second-order activation attack successful around 3,700 (§VI-C–E, p.204).

## Methods and limits

Known architecture, dataflow and inputs; physical supply-current measurement of a custom FPGA design. Masked arithmetic plus activation protection is order-specific. No full large-model extraction, GPU implementation or production accelerator benchmark. Abstract/body overhead discrepancy left unresolved rather than copying either value uncritically.
