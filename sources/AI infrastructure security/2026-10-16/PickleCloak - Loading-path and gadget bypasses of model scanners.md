---
type: "source"
kind: "paper"
title: "The Art of Hide and Seek: Making Pickle-Based Model Supply Chain Poisoning Stealthy Again"
author: ["Liu, Tong", "Meng, Guozhu", "Zhou, Peng", "Deng, Zizhuang", "Yao, Shuaiyin", "Chen, Kai"]
issued: 2025-08-27
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.19774"
arxiv: "2508.19774"
bib: verified
tier: 1
license: "http://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The Art of Hide and Seek: Making Pickle-Based Model Supply Chain Poisoning Stealthy Again

## Provenance
Found through academic scanner-bypass searches and read in arXiv v1 HTML, especially §§III–V and disclosure discussion. Bib lookup failed with HTTP 429. Other version: USENIX Security 2026 final linked at https://lyutoon.github.io/papers/sec26cycle1-final822.pdf; that edition was located but not read, so results here are explicitly v1. This is one work, not two independent studies.

## Who is behind it
Chinese Academy of Sciences/Shanghai/Shandong academic researchers present PickleCloak and test attacks they constructed. They disclose a $6,000 bounty from Protect AI's Model File Vulnerability program, which both supports the research and has a commercial interest in detecting these flaws. Vendor acknowledgment is reported by the authors, not independently verified here.

## Facts
- Analysis and auditing of NumPy, Joblib, PyTorch, TensorFlow/Keras and NeMo identified “22 distinct pickle-based model loading paths” (§IV-A; Table I). The experiments construct explicit malicious test payloads across those paths; 19/22 evade all four tested scanners (§V-A). Exact anchor: “19 completely evade all existing scanners”. Original synthetic evaluation, arXiv v1 August 2025; no public-hub prevalence denominator. ^f1
- Of nine scanner-exception paths, “7 of 9 EOP instances can bypass all scanners” (§V-A). Original synthetic tests; EOP means Exception-Oriented Programming. These are selected cases discovered by the authors, not nine randomly sampled hub files. ^f2
- Researchers identified 133 exploitable gadgets, 129 attack and four helper gadgets (§IV-B), with an “overall bypass rate of 89%” against the best tested scanner, Protect AI's online service (§V-B, Figure 7). Original attack-set result; figure percentage is supported by prose, not independently digitized. ^f3
- Baselines include “PickleScan@V0.0.26” and “ModelScan@V0.8.5”, plus HF Picklescan and HF Protect AI (§V). Original configuration, 2025 preprint. Authors report Protect AI subsequently upgraded its online scanner and Keras patched a nested-archive path in 3.9.0 (§V-C); this is a disclosure-era result, not current live-platform recall. ^f4

## Views
- Liu and colleagues argue scanners must follow actual framework loading/decoding paths and consider less obvious risky functions (§VI). Their reasoning is parser disagreement and executable gadgets outside simple denylists; no population-wide attack probability is estimated. ^v1

## Summary
PickleCloak investigates two ways scanners and loaders diverge. First, a framework may decode compression, nested archives or alternative packaging before reaching Pickle, while a scanner stops at the outer format or throws an exception. Second, a Pickle stream may invoke a function that appears innocuous but provides a useful file, network or execution primitive. Static analysis, manual auditing and generated gadgets produce test artifacts for these two surfaces.

The headline rates describe this deliberately adversarial test set. They show concrete missed execution paths, not the share of hub models carrying malware. Nineteen of 22 discovered loading paths and seven of nine exception instances bypass all four evaluated scanners. Among 133 gadgets, even the best-performing online service misses 89%. Scanner versions and disclosure timing are essential: the authors report patches and online upgrades after reporting their findings. Later measurements must test those updated implementations rather than reusing the old percentages. The paper does not estimate false positives on a representative benign corpus or measure signing adoption. Its main contribution for this question is a systematic explanation and demonstration of false-negative mechanisms beyond extension-based scanning.

## Key numbers
- 22 loading paths, 19 universally missed; nine exception instances, seven universally missed (§V-A; f1–f2).
- 133 gadgets, 89% bypass against the strongest tested scanner (§V-B; f3).

## Methods and limits
Selected attacks found through code analysis rather than random sampling. Online scanner state can change; exact experiment timestamps are not specified. No exploits executed in this library run; final conference edition remains to compare.
