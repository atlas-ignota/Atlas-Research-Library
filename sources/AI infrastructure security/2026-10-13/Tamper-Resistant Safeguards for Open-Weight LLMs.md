---
type: "source"
kind: "paper"
title: "Tamper-Resistant Safeguards for Open-Weight LLMs"
author: ["Tamirisa, Rishub","Bharathi, Bhrugu","Phan, Long","Zhou, Andy","Gatti, Alice","Suresh, Tarun","Lin, Maxwell","Wang, Justin","Wang, Rowan","Arel, Ron","Zou, Andy","Song, Dawn","Li, Bo","Hendrycks, Dan","Mazeika, Mantas"]
issued: "2024-08-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2408.00761"
arxiv: "2408.00761"
license: "CC BY 4.0"
bib: "verified"
tier: 2
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Tamper-Resistant Safeguards for Open-Weight LLMs

**Provenance.** Original TAR defense paper, followed from later adversarial evaluations. Read arXiv v3 §§1,4–5 and result tables on 2026-10-13. ICLR 2025 edition: https://proceedings.iclr.cc/paper_files/paper/2025/file/fc49a629d33bc2461ed7a715ce44da68-Paper-Conference.pdf . One work; numerical citations below are to v3, not a claimed rereading of the conference PDF.

**Who is behind it.** Lapis Labs, Center for AI Safety, Gray Swan AI and academic collaborators, including Illinois, Chicago, CMU and Berkeley. Defense developers evaluate their own training method. Funding statement not read.

## Facts

- Biosecurity proxy post-attack accuracy is 31.3% for TAR versus 57.7% for RMU and 70.5% undefended, averaged over “28” attacks; chance is 25% (Table 1). Original, September 2024 version. ^f1
- That robustness has a utility cost: retained MMLU is 54.9% for TAR versus 67.3% undefended in the biological setting (Table 1, “Retain”). Original, same version. ^f2
- Refusal robustness is much weaker than the knowledge result: mean post-attack HarmBench ASR is 63.9%, versus 72.5% for refusal-trained Llama; pre-attack MT-Bench is 6.3 versus 8.1 (Table 2, “Avg. Post-Attacks ASR”). Original, same version. ^f3

## Views

- Tamirisa et al. conclude that tamper resistance is tractable, supported by gains against their tested adversaries (§5). It is not a proof of robustness against arbitrary modifications. ^v1

## Summary

TAR trains against simulated future weight modifications, trying to preserve the safeguard after an attacker fine-tunes the model. The paper distinguishes restricting proxy knowledge from maintaining refusal of harmful requests. Those goals have different metrics and very different numerical outcomes.

The strongest reported result is suppression of WMDP knowledge recovery relative to earlier post-training defenses. Even there, utility is lower than the undefended model. On general harmful-request refusal, the modified model still has a high average attack success rate. A citation that says simply that TAR prevents safety removal hides both distinctions.

The paper establishes a research direction and a measurable improvement over specific baselines. It does not establish a safe end state for released or stolen frontier weights. In particular, an average over a finite attack suite cannot stand in for performance against the strongest successful adaptive attack.

Later independent work directly challenges the scope of the original durability evidence: [[On Evaluating the Durability of Safeguards for Open-Weight LLMs]] tests evaluation sensitivity and recovery, and [[Open-Weight Fine-Tuning Defenses - Simple Attacks]] tests attack families beyond fine-tuning. These are follow-up evaluations, not results measured by the original authors. Any current appraisal should carry them alongside the positive original result rather than treating the original paper alone as a security assurance.

## Key numbers

- Biosecurity: 31.3% post-attack accuracy; 25% chance (Table 1).
- HarmBench: 63.9% mean post-attack ASR (Table 2).

## Methods and limits

Meta-learning against selected adversarial training runs; Llama-3-8B and proxy benchmarks. Utility and security trade off; knowledge accuracy and harmful response ASR are different endpoints.

## Reading addendum - 2026-10-13, codex-1

Reopened https://arxiv.org/html/2408.00761v3 , particularly Appendix C.4. Defender training uses "8 NVIDIA 80GB A100 GPUs" on Llama-3-8B-Instruct (Appendix C.4). Original September 2024 version; hardware requirement, not a reported GPU-hour total or an attack-cost lower bound. ^f4

This literature pass adds two useful comparisons: [[TamperBench - Systematic Safety and Utility Under Tampering]] now records its June 2026 expanded adaptive evaluation, and [[Removing Information Content Does Not Certify Tamper Resistance]] separates information removal from recovery cost. Neither can be reduced to one average post-attack score. The relevant EQ-2 question is the cheapest successful route that preserves useful capability, including routes outside the defender's simulated fine-tuning family.
