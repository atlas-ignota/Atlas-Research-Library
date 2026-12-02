---
type: source
kind: paper
title: "VerifyML: Obliviously Checking Model Fairness Resilient to Malicious Model Holder"
author: ["Xu, Guowen","Han, Xingshuo","Deng, Gelei","Zhang, Tianwei","Xu, Shengmin","Ning, Jianting","Yang, Anjia","Li, Hongwei"]
issued: 2022-10-16
publisher: "arXiv"
link: "https://arxiv.org/abs/2210.08418"
arxiv: "2210.08418"
accessed: 2026-10-21
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# VerifyML: Obliviously Checking Model Fairness Resilient to Malicious Model Holder

**Provenance.** Imported the dot draft and checked arXiv v1: threat model, fairness-measurement section, evaluation setup and Table IV. Bibliographic fields match the identifier helper and displayed byline. No later publication edition was substantively checked.

**Who is behind it.** The byline identifies Nanyang Technological University, Fujian Normal University, Jinan University and University of Electronic Science and Technology of China affiliations. The authors evaluate their own cryptographic framework. No independent replication or code audit was checked; no paper-specific funding statement was identified in the examined portions.

## Facts

- "The model holder is malicious" while the client is generally assumed semi-honest; both know the network architecture and the client holds a private test set (section II-A). As of 2022-10-16; original framework specification. This does not assume two mutually malicious parties. ^f1
- Table IV's ResNet18/LAN running-time columns report Overdrive/VerifyML online times of 177.0/5.5 seconds, versus total times of 238,951.2/114,008.6 seconds. VerifyML preprocessing alone is 114,003.1 seconds. The table labels online speedup "32.2" times but total speedup "2.1" times. Section V-D describes single-query inference on ResNet-18/CelebA and LeNet/C-MNIST. As of 2022-10-16; original author-reported measurements, with row/column spans checked directly. ^f2
- The client computes an "empirical fairness gap" from test predictions (section II-C; consistency check in section IV-C). The definition is credited to Shahar Segal and colleagues, [Fairness in the Eyes of the Data: Certifying Machine-Learning Models](https://arxiv.org/abs/2009.01534), AIES 2021, pp. 926-935 (reference 38, not independently read). As of 2022-10-16; the use within VerifyML is original, while the fairness formulation repeats that earlier work. ^f3

## Views

- Xu and colleagues present private testing with malicious-model-holder resistance as a route to checking fairness without exposing the parties' private inputs. Their empirical evidence measures protocol costs, while their security claims depend on the cryptographic construction and assumptions; the proof was not audited here. ^v1

## Summary

VerifyML implements secure model inference so a client can evaluate a model on its private test set while the holder keeps numerical parameters private. It uses an asymmetric threat model: the model holder may deviate, but the client follows the protocol. Authenticated computation and consistency checks aim to detect the holder's cheating; the fairness estimate is computed locally from resulting predictions. This is evidence about private evaluation machinery, rather than a universal certificate of fair behavior.

Its performance advantage depends strongly on the phase being measured. For ResNet-18 in the LAN setting, Table IV gives 5.5 seconds online against Overdrive's 177.0 seconds, a reported 32.2 times improvement. Including preprocessing changes the comparison to 114,008.6 versus 238,951.2 seconds, a reported 2.1 times improvement. VerifyML's preprocessing is 114,003.1 seconds. Those single-query timings should accompany any headline about fast online evaluation (section V-D).

The baseline implementation also treats the client as semi-honest (opening of section V), so the authors explicitly try to avoid crediting all improvements to a weaker threat model. The checked experiments concern ResNet-18/CelebA and LeNet/C-MNIST. They do not establish that a private test set represents deployment populations, that discrimination falls, or that a later deployed model is the same model that was evaluated.

## Key numbers

- ResNet18/LAN online: Overdrive 177.0 s, VerifyML 5.5 s; reported speedup 32.2 times (Table IV; f2).
- Total: 238,951.2 s versus 114,008.6 s; VerifyML offline 114,003.1 s; reported total speedup 2.1 times (same rows/columns; f2).

## Methods and limits

- Read exact primary passages and inspected multilevel HTML headers/cells. Timing is per the authors' laboratory/network setup, not independently replicated. Formal proofs, implementation and test-set representativeness were not audited.
