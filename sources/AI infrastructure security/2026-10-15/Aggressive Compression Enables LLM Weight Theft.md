---
type: source
kind: paper
title: "Aggressive Compression Enables LLM Weight Theft"
author: ["Brown, Davis", "Rivera, Juan-Pablo", "Hendrycks, Dan", "Mazeika, Mantas"]
issued: 2026-01-03
publisher: "arXiv"
link: "https://arxiv.org/abs/2601.01296"
arxiv: "2601.01296"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Aggressive Compression Enables LLM Weight Theft

**Provenance.** Found through broad weight-theft searches; verified with bib. Read v1 HTML §§1–5 and Appendices B–D, and checked the PDF's Table 1 and methods. Other appendices are archived, not substantively validated here. Aggressive Compression Enables LLM Weight Theft - Full text.

**Who is behind it.** Brown is affiliated with the University of Pennsylvania, Rivera with Georgia Tech, and Hendrycks/Mazeika with the Center for AI Safety. The acknowledgment names MATS, Open Philanthropy and CAIS compute support. It is author-run compression research plus an illustrative risk model; CAIS's security advocacy should be distinguished from the measurements.

## Editions

The arXiv record has one version, January 3, 2026. Its comments identify an early version at the NeurIPS 2024 SoLAR workshop, with an [early workshop PDF](https://openreview.net/pdf/6224e8f8a640d660f25a1d0d7ca20f6179816879.pdf). That version was located but not read; it is an earlier edition, not independent corroboration.

## Facts

- The attack model starts after the attacker has "gained access to unencrypted model weights" (§3.1, PDF p.3). Initial compromise and hardware security are outside scope. Original research assumptions, January 3, 2026. ^f1
- Qwen2-1.5B at 1.15 bits/parameter reaches MMLU 54.9 versus 56.5 uncompressed, after a 1-billion-token recovery budget. Exact table descriptor: "with a budget of 1 billion tokens" (Table 1, p.7; recovery method §4.2, p.6). Original experiment, same date; the difference is 1.6 percentage points. ^f2
- Qwen2-7B at approximately 1.5 bits/parameter reaches MMLU 48.5 versus 70.5 uncompressed, after 50 million recovery tokens. The text specifies "limited to 50 million tokens" (§4.2, p.6; Table 1, p.7). Original experiment, same date; near-retention on 1.5B does not establish equal retention at 7B. ^f3
- Llama-3-70B's 0.1-bit/parameter result measures weight-space reconstruction error. The Figure 10 caption says "we do not run full evaluations on Llama 3 models" (p.13). Original limit, same date; 160-fold compression is not a demonstrated usable 70B checkpoint. ^f4
- The timing model assumes up to 200,000 attacker daily users, steganographic fraction 0.1, 32-fold compression, 1.8 trillion FP16 parameters and daily detection probability 0.001. Table 2 calls these "Order-of-magnitude estimates" (Appendix D, p.12). Original scenario assumptions, same date; these are not measurements of GPT-4 or a lab's live controls. ^f5
- Computation for compression on the compromised server is omitted from the timing model: "does not factor in the computational costs" (Appendix C, p.10). Original model limitation, same date; detectable clustering activity could change outcomes. ^f6

## Views

- Brown and colleagues argue that attackers can tolerate expensive recovery outside the victim's datacenter, trading repair compute for a smaller payload. This plausibly weakens bandwidth-only defenses; confidence is not quantified, and the near-retention experiment is on a small model. ^v1
- They favor forensic watermarks as cheap and promising. Their tested watermark survives ordinary fine-tuning, but they explicitly do not evaluate adversarial removal (§5.3). Attribution is a post-loss response, rather than evidence of prevented export. ^v2

## Summary

The important distinction is between compression for efficient inference and compression for theft. An attacker only needs to transmit a compact representation, then can spend additional compute reconstructing and retraining it elsewhere. Standard inference quantization benchmarks can therefore understate the useful compression available after a breach.

The strongest task-level result here is Qwen2-1.5B: roughly one-bit weights followed by substantial recovery training retain much of the measured MMLU score. It is not a lossless checkpoint copy. Results on Qwen2-7B have a substantially larger performance loss at the lowest tested bit rate, and Llama-3-70B is assessed by weight-space error without end-to-end task evaluation. The abstract's broad compression language should not erase those differences.

The authors combine compression with a simple network model to estimate export time and survival before detection. They assume plaintext weight access, controllable outputs, many receiving accounts and fixed daily detection probability. Consequently, their risk estimates concern a conditional export stage; they do not establish a chain that defeats a lab's controls. Multimodal output budgets change the numerical answer enormously.

This work changes how to specify the asset protected by an egress limit: the smallest representation recoverable into a sufficiently capable model, plus attacker repair resources, matters more than the original FP16 file size. A red-team test would still need to demonstrate readable weight access, feasible on-server compression, a receiving channel, and useful recovery before defenders close the channel.

## Key numbers

- Measured: 1.15 bits/parameter, 1 billion recovery tokens, MMLU 54.9 versus 56.5 on Qwen2-1.5B (Fact 2).
- Measured: approximately 1.5 bits/parameter, 50 million recovery tokens, MMLU 48.5 versus 70.5 on Qwen2-7B (Fact 3).
- **Arithmetic check, this lane:** 16/1.15 is approximately 13.9-fold relative to FP16. The paper's nearby characterization as 16-fold is approximate, rather than the exact ratio for that row.
- **Illustration calculated here from Table 2:** at 200,000 attacker daily users, text-only egress of 240,000 bits/user/day, 10% covert capacity and 32-fold compression, exporting 2.88×10¹³ original bits takes 187.5 days. Replacing text-only with the assumed text-plus-image egress of 12,240,000 bits/user/day gives approximately 3.68 days. These are conditional arithmetic, not observed intrusion durations.

## Methods and limits

Compression sweeps select hyperparameters using weight MSE; recovered task performance uses MMLU and C4 loss. The recovery budget, model family, task and bit rate must remain attached to each result. Weight-space fidelity on larger models does not establish preserved dangerous capabilities.

The exfiltration model holds per-day detection risk fixed and does not model increased detectability from compression work. Sybil access, steganographic capacity, 32-fold payload reduction and the assumed trillion-parameter target are scenario inputs. The moving-target and watermark experiments assess limited constructions, not a complete SL3/SL4 deployment. No malicious incident, autonomous self-exfiltration, or frontier-weight theft is observed.

## Additional reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Re-read the archived original full text's recovery-training paragraphs and Table 1 (PDF pp.6–7), and reverified bib. This adds a threshold interpretation, not a rerun of compression experiments.

### Facts

- The Qwen2-1.5B recovery method uses "a combined 1 billion tokens" of continued pretraining and supervised finetuning (§4.2, p.6). Table 1 gives MMLU 54.9 at 1.15 BPP versus 56.5 uncompressed. Original January 2026 experiment. The useful exported description and the receiver's repair computation must be considered together. ^c2bw-f1

### Threshold calculation and limits

Using the nominal 1.5 billion parameters and the reported 1.15 bits/parameter gives approximately 215.625 decimal MB of weight representation before any overhead not included in the BPP accounting. At an illustrative aggregate 50 GB/month, that many bits takes 0.129375 days, about 3.1 hours, assuming uniform full use of the cap over a 30-day month. **This is this lane's nominal arithmetic**, not measured wall-clock theft, not a certified complete archive size, and not a proposed frontier cap. On-server encoding, metadata, actual parameter count, channel coding, detection and the billion-token recovery effort add prerequisites.

It illustrates why RAND's old quota example must not be applied to a substantially smaller recoverable asset. No result here establishes a universally minimal dangerous-capability description. The 7B and 70B qualifications above remain material; do not extrapolate small-model near-retention to full frontier recovery. ^c2bw-v1

