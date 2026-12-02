---
type: source
kind: paper
title: "BAIT: Large Language Model Backdoor Scanning by Inverting Attack Target"
author: ["Shen, Guangyu", "Cheng, Siyuan", "Zhang, Zhuo", "Tao, Guanhong", "Zhang, Kaiyuan", "Guo, Hanxi", "Yan, Lu", "Jin, Xiaolong", "An, Shengwei", "Ma, Shiqing", "Zhang, Xiangyu"]
issued: 2025-05-12
publisher: "2025 IEEE Symposium on Security and Privacy (SP)"
doi: "10.1109/sp61157.2025.00103"
link: "http://dx.doi.org/10.1109/SP61157.2025.00103"
license: "https://doi.org/10.15223/policy-029"
tier: 2
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics", "Backdoors, data poisoning and secret loyalties"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# BAIT: Large Language Model Backdoor Scanning by Inverting Attack Target

**Provenance.** Primary detector paper found by the parallel literature reader. Read the author-hosted 19-page edition, methods, §6 and adaptive experiments: https://tao.aisec.world/assets/pdf/SP25_Shen.pdf. IEEE metadata and bibliography helper checked. One work, including the open author copy.

**Who is behind it.** Purdue, Utah and UMass Amherst researchers; support includes NSF, IARPA TrojAI, DARPA VSPELLS and ONR (§9). This is partly a TrojAI research output, not evidence that a new government programme funded it.

## Facts

- Evaluation includes "153 LLMs" (§1, p.2); reported mean model-level ROC-AUC is 0.98. May 2025; original benchmark, not a per-query detection rate. ^f1
- BAIT scores "1.00" ROC-AUC on twelve TrojAI Round 19 models (§§1,6.1, pp.2,10–12). May 2025; original, one fixed-target round. ^f2
- At 20% poison plus 20% negative training, Q-score is "0.8925", below the 0.9 cutoff (Table 5, p.13). May 2025; original adaptive evasion; attack BLEU score remains 91%, clean BLEU falls from 11.21% to 7.56%. ^f3

## Views

- Shen and colleagues acknowledge that "an adaptive attack with extensive poisoning and negative training can bypass BAIT" (§6.2, p.14), with utility and stealth costs in their experiment. ^v1

## Summary

BAIT searches for strongly coupled tokens in a backdoor's target response instead of reconstructing its trigger. It needs token probabilities, which the authors call soft-label black-box access. Its favorable TrojAI result concerns one twelve-model round, alongside a larger constructed evaluation that includes open models through 70B scale.

Library assessment (inference): the operational distinction is whether a model interface reveals enough probability information for the scan. A text-only endpoint should not be assumed to provide the same capability. A recovered target can help focus an investigation, but a suspicious sequence alone does not locate the original poison or prove that an anomalous model was maliciously trained.

This result also narrows the historical interpretation of TrojAI. The programme's poor instruction-round result can coexist with useful detection on earlier fixed-target tasks. Claims that LLM detection was entirely unsuccessful should name the particular round and assumptions. Equally, the adaptive table prevents generalizing BAIT's high average AUC into an assurance claim. Those proposed tests are our inference; this source does not certify absence of hidden loyalties.

## Key numbers

- 153 models; average ROC-AUC 0.98 (§1; f1).
- Twelve TrojAI models, ROC-AUC 1.00 (§6.1; f2).
- Evasive Q-score 0.8925 at 40% total modified examples (Table 5; f3).

## Methods and limits

Fixed-response dependency is central. Vocabulary enumeration affects runtime. Adaptive attack/clean “accuracy” in Table 5 uses BLEU similarity.
