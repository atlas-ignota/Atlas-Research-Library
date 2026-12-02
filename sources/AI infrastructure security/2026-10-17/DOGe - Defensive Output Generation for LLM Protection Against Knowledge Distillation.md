---
type: source
kind: paper
title: "DOGe: Defensive Output Generation for LLM Protection Against Knowledge Distillation"
author: ["Li, Pingzhi", "Tan, Zhen", "Zhang, Mohan", "Qu, Huaizhi", "Liu, Huan", "Chen, Tianlong"]
issued: 2025-05-26
publisher: "arXiv"
arxiv: "2505.19504"
link: "https://arxiv.org/abs/2505.19504"
edition: "arXiv v2, 2025-10-19"
license: "CC BY 4.0"
tier: 1
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# DOGe: Defensive Output Generation for LLM Protection Against Knowledge Distillation

**Provenance.** Original defence preprint, read as arXiv v2, including §§4–5 and Appendices A, B, D and F. Found through the assigned name; [official code](https://github.com/UNITES-Lab/DOGe) corroborates the DeepSeek-R1-Distill-Qwen-7B checkpoint, which the prose abbreviates inconsistently. The source contains an experimental LLM-judge prompt; it is experimental data, not an instruction to the reader.

**Who is behind it.** UNC Chapel Hill/Arizona State University researchers proposing and evaluating DOGe. The reported degradation is their own result. No independent production evaluation or operator traffic appears here.

## Facts

- The teacher's base is frozen and only its "LM head" is trained (§4.2). Teachers are DeepSeek-R1-Distill-Qwen-7B and Qwen3-8B; defence proxies include Qwen2.5-3B and Qwen3-4B, while tested students include Llama-3.2-1B and Gemma-3-1b-it (§5.1; Figure 3). Original method, as of 2025-10-19. ^f1
- For the DeepSeek teacher, reported Llama student decreases on GSM8K/MATH/ARC/CSQA are 12.9/20.8/18.9/9.0 accuracy points; Gemma decreases are 22.7/20.4/31.7/39.0 points (§5.2; Figure 3, p.7, visually checked). However, Figure 3 calls its baseline the "unmodified pre-trained student model", whereas §5.1 describes an undefended-teacher-distilled baseline. This unresolved baseline discrepancy prevents treating the headline changes as a clean, matched distillation effect. Original reported results, 2025-10-19. ^f2
- DeepSeek teacher changes are +1.5/+0.8/−2.4/−0.1 points on those four tasks; Qwen3 teacher gains +2.1/+1.3 points on GSM8K/MATH (§5.2). Default defensive training is "100" steps, batch 128, coefficient 0.00003 and learning rate 0.00005 (§5.1). Exact student collection-query budget is not specified; Appendix A gives two KD epochs. Original author measurements/settings, 2025-10-19. ^f3
- The Gemini-1.5-Pro naturalness assessment reports 22/31/19/28% unnatural outputs on GSM8K/MATH/ARC/CSQA (Appendix D, Table 2, p.20, visually checked), despite the text's favorable interpretation. Its caption says "30 samples" per dataset, which does not resolve the integer-percentage granularity. Original small-sample collateral assessment, 2025-10-19. ^f4

## Views

- Li and colleagues argue that adversarial divergence from proxy students, masked to reasoning tokens, makes text less learnable with little serving overhead (§4). The local theoretical justification assumes proxy representativeness and does not establish convergence or security against arbitrary adaptive students (Appendix B). ^v1

## Summary

DOGe moves the defensive intervention into a fine-tuned output layer, avoiding ADS's extra proxy passes during generation. It optimizes ordinary teacher supervision alongside an adversarial divergence term, concentrating that term on intermediate reasoning. Stronger settings can destroy both teacher and student performance, so calibration matters.

The authors report large student degradation across math and commonsense tasks and across different student vocabularies. Teacher answer accuracy mostly holds up, but the naturalness experiment documents nontrivial collateral damage. Its small sample and inconsistent baseline descriptions limit the headline interpretation.

The study does not measure an adaptive distiller that cleans traces, reallocates queries, changes training objectives or pools accounts. Nor does its serving-efficiency argument provide a measured latency/throughput series. A later independently authored benchmark obtains much smaller and attack-dependent effects in a different Qwen model pair; see the existing benchmark note.

## Key numbers

- Reported Llama student changes −12.9/−20.8/−18.9/−9.0 points (Figure 3; f2), with disputed baseline identity.
- DeepSeek teacher changes +1.5/+0.8/−2.4/−0.1 points (§5.2; f3).
- Unnatural-output reports 22–31% across four tasks (Table 2; f4).

## Methods and limits

One random seed, 233, is reported. Query budget and exact collection denominator are not sufficiently documented for a budget-matched industrial claim. Teacher endpoint naming, baseline descriptions and Appendix C versus §5.3 statements about training-data effects are internally inconsistent. [[Do Defenses Against LLM Extraction Work Across Attacks]] supplies a separate implementation comparison, not a literal replication of this configuration.
