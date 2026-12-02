---
type: "source"
kind: "paper"
title: "DeepEM: Deep Neural Networks Model Recovery through EM Side-Channel Information Leakage"
author: ["Yu, Honggang","Ma, Haocheng","Yang, Kaichen","Zhao, Yiqiang","Jin, Yier"]
issued: "2020-12-07"
publisher: "2020 IEEE International Symposium on Hardware Oriented Security and Trust (HOST)"
link: "https://doi.org/10.1109/HOST45689.2020.9300274"
doi: "10.1109/host45689.2020.9300274"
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

# DeepEM: Deep Neural Networks Model Recovery through EM Side-Channel Information Leakage

**Provenance.** Original HOST 2020 paper, found through TPUXtract and followed to an [author-hosted manuscript](https://mahaocheng.me/assets/pdf/HOST_2020_DeepEM.pdf). Read threat model, methodology, experiments and conclusion. DOI helper verified publication metadata; the read manuscript numbers its own pages 1–10, rather than the proceedings' 209–218.

**Who is behind it.** University of Florida and Tianjin University researchers report their own FPGA experiments. This is an academic attack paper. Its abstract and conclusion use broad model-recovery language; the method separates physical structure inference from subsequent query-based learning.

## Facts

- The attacker has "non-invasive and passive access" to the device, can choose inputs and observe input/output behavior, and collects EM measurements (§III, manuscript pp.3–4). As of December 2020; original threat model. The implemented target is a ZYNQ XC7000/Pynq-Z1 FPGA binarized-neural-network accelerator, measured with a near-field probe at the chip surface (§IV-A and §V-A). No GPU or commercial data-centre ASIC is tested. ^f1
- EM timing and waveform analysis reveal layer boundaries, types and depth, but "not all network hyper-parameters can be accurately recovered" (§IV-A, p.5). As of publication; original result/limit. Other dimensions are guessed within restricted candidate sets and assessed by training candidate structures (§V-B1, pp.7–8). ^f2
- After architecture selection, the researchers "train the substitute models" (§V-B2, p.8), using victim-labeled synthetic samples and adversarial active learning. As of publication; original method. Numerical weights are estimated through surrogate learning, not directly read from EM leakage or shown equal to the victim's weight tensors. ^f3
- The ConvNet surrogate reaches "80.40%" task accuracy versus the victim's "81.25%" (§V-B2, p.8). As of publication; original measurement on the same test set, not a weight-recovery percentage. These values are given in prose; no flattened table alignment is needed. ^f4

## Views

- Yu and colleagues argue that physical architecture information reduces the search burden for black-box parameter estimation and that adversarially generated samples improve the surrogate compared with random ones (§V). They leave effective defenses to future work (§VII); no mitigation is experimentally evaluated. No numerical confidence is supplied. ^v1

## Summary

DeepEM combines two mechanisms that should remain separately attributed. First, near-field EM observations during inference reveal timing and layer-type patterns on an FPGA BNN implementation. The authors translate those patterns into architecture constraints, enumerate plausible remaining dimensions and train candidate architectures. Noise and incomplete physical identifiability mean that the architecture is not simply decoded in full from a waveform.

Second, a selected structure is trained using input/prediction pairs from the victim. The proposed adversarial active-learning scheme produces more informative samples and improves functional task performance over random sampling. Its ConvNet result, 80.40% versus the victim's 81.25%, is evidence for a useful surrogate. It does not establish exact numerical weight extraction, despite the paper's broad terminology about obtaining a copy.

The implementation uses a Pynq-Z1 development board, binarized models, chip-surface probing and attacker-selected queries. It offers an important early bridge from physical side-channel architecture leakage to conventional functionality theft. It does not demonstrate proximity-only extraction without input access, an attack on a data-centre accelerator, or an evaluated countermeasure. The reported VGGNet relative-performance claims likewise concern surrogate task performance, not the fraction of original parameters recovered.

## Key numbers

- ConvNet surrogate 80.40% versus victim 81.25% classification accuracy (§V-B2, p.8; f4).
- Architecture studies use 12-layer ConvNet and 23-layer VGGNet (§V-A, pp.6–7); smaller LeNet/AlexNet case results are not detailed.

## Methods and limits

EM-derived structural constraints followed by candidate training and victim-query-based surrogate learning; known/chosen inputs and observable predictions are needed for the latter stage. The manuscript's title does not mean that EM recovered exact weight values. No accelerator mitigation or data-centre experiment.
