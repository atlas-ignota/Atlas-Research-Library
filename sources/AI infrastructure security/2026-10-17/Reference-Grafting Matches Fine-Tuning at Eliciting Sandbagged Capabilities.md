---
type: source
kind: paper
title: "Reference-Grafting Matches Fine-Tuning at Eliciting Sandbagged Capabilities"
author: ["Le, Linh","Tan, Hong Kiat","Williams-King, David"]
issued: "2026-08-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2608.29458"
arxiv: "2608.29458"
license: "CC BY-SA 4.0"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hidden-capability detection and audit limits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Reference-Grafting Matches Fine-Tuning at Eliciting Sandbagged Capabilities

**Provenance.** Primary arXiv v1, found by forward search from Greenblatt et al. Read methods, main results, reference-access limitations and reproducibility appendix. Main Tables 1–2 visually checked against PDF p.5. The bib helper verified the title and authors.

**Who is behind it.** Lida Safety, UCLA and ERA researchers evaluate their own activation-editing method and release model organisms/code. It is capability-audit research on constructed sandbagging models, not an independent security certification of a deployed lock.

## Facts

- The tested LoRA password locks span "eleven models" spanning1.5–32B (Table 1 caption, p.5). Architectures include Qwen, Llama and Gemma. Table 1 reports 94–101% recovery of the honest-minus-sandbagged accuracy gap, not absolute task accuracy. As of 2026-08-29; original experiments. ^f1
- The elicitor requires "paired honest/sandbag activations" (§3.3, p.3). In password-lock experiments the honest reference is collected with the password; omitting the token from the grafting algorithm does not eliminate that privileged access requirement. It needs white-box activation interception, rather than ciphertext-only or API-only access. Original setup. As of 2026-08-29; original source. ^f2
- "2–5 captures" suffice in the small-data reference experiment (Table S1, p.9), with fixed circuits and additional end-to-end selection tests. Main experiments ordinarily fit about 40 paired captures. These are examples of honest and suppressed activations, not two stolen-weight-only examples. As of 2026-08-29; original source. ^f3
- A "fully password-free reference" recovers only about 28% of the gap in the authors' cross-task Qwen2.5-1.5B sanity check (Discussion, p.7; appendix p.8). Privileged ARC references transfer to WMDP much more strongly; mechanism transfer fails. As of 2026-08-29; original source. ^f4
- The method runs at "forward-pass cost" (§4.2, p.4). Appendix p.8 lists two RTX3090 24GB GPUs for most experiments and rented larger GPUs for 27–32B models; it gives no complete attack GPU-hour or wall-time total. Original hardware disclosure. As of 2026-08-29; original source. ^f5
- "free decoding" reveals incoherence for the released circuit-broken organism (§4.6, p.6). Its apparent approximately 94–99% raw generated-answer recovery becomes about 35% coherent recovery; plain password locks recover coherently. Original endpoint comparison, not a general circuit-breaker security claim. As of 2026-08-29; original source. ^f6

## Views

- Le and colleagues argue that a thresholded, low-rank suppression gate explains why setting an activation coordinate to an honest reference works when additive steering fails. They identify obtaining a trustworthy same-mechanism reference as the unresolved practical obstacle (§5). ^v1

## Summary

Reference-grafting edits selected activation coordinates during inference, leaving model weights fixed. On the authors' eleven constructed password-locked MCQA models it matches fine-tuning's recovery, and code-specialized organisms also show useful code recovery. The study adds an alternative attack to password-locking, but its strongest numbers rely on paired captures of the model behaving honestly, typically obtained with the password. Treating them as a keyless attack given only stolen weights would erase a central precondition.

A separate password-free experiment gets partial recovery. The method's failure against representation-rerouted organisms and the distinction between answer logits and coherent generation further limit generalization. Model sizes reach 32B, but cost reporting is hardware and forward-pass characterization, not a priced end-to-end key-recovery exercise.

## Key numbers

- 1.5–32B, eleven MCQA locks; 94–101% gap recovery (Table 1).
- 2–5 privileged paired captures in the reference-ablation experiment (Table S1).
- Approximately 28% gap recovery in the password-free reference sanity check (Discussion/appendix).

## Methods and limits

Authors' constructed LoRA/GRPO organisms, held-out tasks, random-direction controls and multiple seeds; no independent replication here. Code references use teacher-forced reference completions. Distinguish activation capture, circuit selection and inference-time edits when counting cost.

## Versions and access

https://arxiv.org/pdf/2608.29458v1 . Related original: Stress-Testing Capability Elicitation With Password-Locked Models.
