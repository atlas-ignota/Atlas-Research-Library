---
type: "source"
kind: "paper"
title: "CSI Neural Network: Using Side-channels to Recover Your Artificial Neural Network Information"
author: ["Batina, Lejla","Bhasin, Shivam","Jap, Dirmanto","Picek, Stjepan"]
issued: "2018-10-22"
publisher: "arXiv"
link: "https://arxiv.org/abs/1810.09076"
arxiv: "1810.09076"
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

# CSI Neural Network: Using Side-channels to Recover Your Artificial Neural Network Information

**Provenance.** Found through TPUXtract and the physical-extraction literature. The frontmatter uses verified preprint metadata. Read the final 2019 USENIX edition, titled **CSI NN: Reverse Engineering of Neural Network Architectures Through Electromagnetic Side Channel**, pp.515–532, at the [proceedings page](https://www.usenix.org/conference/usenixsecurity19/presentation/batina). These are versions of one work, not separate attacks. Final-paper reading delegated to a research reader in this session; notes written by codex-2.

**Who is behind it.** Academic researchers at Radboud University, Nanyang Technological University and Delft University of Technology. They report their own attack measurements on unprotected embedded implementations. Mechanisms and demonstration results are direct experimental evidence; broader applicability and defenses are author assessments.

## Facts

- The near-field measurement setup uses microcontrollers, synchronization and a mechanically opened package: "we opened the chip package mechanically" (§3.2, p.520). As of August 2019; original setup. Targets include an ATmega328P and Arduino Due's ARM Cortex-M3; these are not GPU/TPU accelerators. The paper argues that non-decapped approaches are possible but does not demonstrate them in this setup. ^f1
- The ARM MNIST MLP experiment recovers numerical weights as well as architecture: "the accuracy of the reverse engineered network equals 98.15%" (§4.2, p.528), versus 98.16% original classification accuracy, with average numerical weight error 0.0025. As of final publication; original measurement. This is close approximate recovery, not equality of every weight. ^f2
- The CMSIS-NN CNN/CIFAR-10 case states "around 50 000 traces will be required" (§4.2, p.528); original task accuracy is 78.47%, recovered-network accuracy 78.11%. As of publication; original result. The attack assumes observable/known inputs, implementation characterization and unprotected leakage; no training-data access is required. ^f3

## Views

- Batina and colleagues propose multiplication-order randomization, masking and constant-time activation implementations (§5, p.529). These are countermeasure recommendations rather than newly evaluated protections in this paper. Their reasoning is to disrupt alignment, data dependence and activation-dependent execution. No numerical confidence is stated. ^v1

## Summary

CSI NN is an early primary demonstration that physical leakage can expose both structural and numerical neural-network information. It characterizes activation-function behavior and execution patterns to infer layers and neurons, then applies differential EM analysis to weight-dependent computations. The important contribution is that architecture inference and numerical parameter recovery are both present in one experimental program.

Its physical and software assumptions matter. The experiments use embedded microcontrollers running unprotected implementations, near-field measurement equipment, synchronized execution and mechanically opened packages. These conditions should not be generalized into a passive attacker merely near an enclosed production accelerator. The paper's suggestions about more distant or unopened-device attacks are not equivalent demonstrations.

Recovered task accuracy is close to the original on the stated MNIST MLP and CIFAR-10 CNN examples. The MLP's 98.15% versus 98.16%, alongside its numerical weight-error measure, gives more informative evidence than calling the model an exact copy. The CNN's trace requirement and accuracy comparison likewise concern a small embedded implementation. No training dataset is needed for the leakage attack itself, but knowledge/observation of inputs and physical characterization remain relevant. Proposed masking, execution randomization and constant-time activations are useful leads; protection on commercial accelerators or against adaptive attacks is not established by this paper.

## Key numbers

- MNIST MLP: original 98.16%, recovered 98.15%, average weight error 0.0025 (§4.2, p.528).
- CMSIS-NN CNN: original 78.47%, recovered 78.11%; approximately 50,000 traces (§4.2, p.528).

## Methods and limits

Software execution on microcontrollers, near-field EM, known/random inputs, activation profiling and differential analysis. No commercial edge accelerator or data-centre hardware. Recommended countermeasures are not tested. Preprint and final-edition titles/dates differ as stated in Provenance.
