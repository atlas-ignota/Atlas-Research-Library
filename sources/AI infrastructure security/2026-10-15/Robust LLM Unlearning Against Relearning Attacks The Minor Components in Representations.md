---
type: "source"
kind: "paper"
title: "Robust LLM Unlearning Against Relearning Attacks: The Minor Components in Representations Matter"
author: ["Xiao, Zeguan","Xu, Xuanzhe","Wang, Yong","Yang, Jian","HU, Yanqing","Chen, Yun"]
issued: "2026-05-12"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.11685"
doi: "10.48550/arXiv.2605.11685"
arxiv: "2605.11685"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Unlearning robustness and capability recovery"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Robust LLM Unlearning Against Relearning Attacks: The Minor Components in Representations Matter

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Worker Lead 15131 led to May v1; checked submission history and read revised October v2 HTML, especially §§3–5 and Appendices A/B/D–K. Metadata follows v2's changed byline, not v1. No code execution or independent replication.

**Who is behind it.** Shanghai University of Finance and Economics; Alibaba; Southern University of Science and Technology; Beihang (HTML affiliation coverage incomplete).. University/Alibaba-affiliated method developers evaluating their own defense; relevant technical work, not independent assurance.

## Facts

- Filtered subsets contain 203 cyber and 144 biological multiple-choice questions , before the 80/20 relearning/evaluation split ; not full-WMDP or held-out counts. Source text: "203 cyber and 144 biological multiple-choice questions" (Appendix G, Dataset details). source edition 2026-05-12; original documented statement; checked 2026-10-15. ^c2i-20261015-139-f1
- At nearly identical Forget accuracy , adding MCU to MLP Breaking+CIR lowers Cyber post-relearning expected accuracy 38.9%→32.6%; pre-attack expected accuracy 23.6%/23.9% . Source text: "nearly identical Forget accuracy" (Appendix I, Table 6). source edition 2026-05-12; original documented statement; checked 2026-10-15. ^c2i-20261015-139-f2

## Views

Xiao and colleagues attribute resistance to low-variance representation changes (§3). Promising mechanism; conditional evidence, not universal immunity. ^c2i-20261015-139-v1

## Summary

MCU redirects forgetting toward minor components. The paired results above support a bounded improvement, not demonstrated capability removal.

## Key numbers

- Filtered subsets contain 203 cyber and 144 biological multiple-choice questions , before the 80/20 relearning/evaluation split ; not full-WMDP or held-out counts. (Appendix G, Dataset details).
- At nearly identical Forget accuracy , adding MCU to MLP Breaking+CIR lowers Cyber post-relearning expected accuracy 38.9%→32.6%; pre-attack expected accuracy 23.6%/23.9% . (Appendix I, Table 6).

## Methods and limits

Appendix G reports expected answer probability, not hard accuracy; WMDP recovery is the maximum 10-epoch-smoothed score over 100 epochs. Theory assumes local linearization, aligned spectral structure and weak shared minor-component signal (Appendix D). Inference-time and quantization recovery remain untested (Appendix A).

**Assessment.** Treat a low benchmark score as a test result, not a certificate that hazardous competence is absent. Adaptive testing here is one specified evaluation, not coverage of arbitrary adaptation.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://arxiv.org/html/2605.11685v2
