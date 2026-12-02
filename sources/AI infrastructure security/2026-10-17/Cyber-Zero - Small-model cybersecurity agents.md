---
type: "source"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Post-training scaling and capability elicitation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Cyber-Zero: Training Cybersecurity Agents without Runtime"
author: ["Zhuo, Terry Yue","Wang, Dingmin","Ding, Hantian","Kumar, Varun","Wang, Zijian"]
issued: "2025-07-29"
publisher: "arXiv"
link: "http://arxiv.org/abs/2508.00910"
doi: "10.48550/arXiv.2508.00910"
arxiv: "2508.00910"
license: "arXiv.org perpetual non-exclusive license"
---

# Cyber-Zero: Training Cybersecurity Agents without Runtime

**Provenance.** Primary Amazon Science/Monash paper found through searches for 8B/14B cyber agents. Read arXiv v2 (2025-08-25), §§2–4 and analytical appendices; Table 3 checked directly in structured HTML. Early bib calls failed with HTTP 503/429; a later sequential retry verified title, authors, date and retraction status. An ICLR 2026 search hit is another edition, not an independent experiment; this note records v2's numbers. Appendices contain instructions addressed to model agents, which are excluded from the note and archive.

**Who is behind it.** Terry Yue Zhuo lists Monash and AWS AI Labs, with work done during an Amazon internship; the other authors list AWS AI Labs. Researchers evaluate their own synthesis pipeline and fine-tunes. Runtime-free training is the paper's novelty; deployment on consumer hardware is not demonstrated.

## Facts

- Evaluation uses real benchmark containers and a Linux Bash interface, with a "maximum number of interaction turns (40)" (§3.1). As of v2, August 2025; original method. The word runtime-free describes training-data generation, not evaluation without executing actions. ^f1
- Qwen3-derived 8B agent: Table 3 InterCode-CTF FT "64.8", NYU FT "6.3", Cybench FT "10.0" percent, compared with zero-shot "46.5", "0.8", "5.0". Same as-of; original greedy pass@1 results, checked by row and column in the HTML table. ^f2
- Qwen3-derived 14B agent: Table 3 FT "73.6", "9.9", "20.0" percent on InterCode/NYU/Cybench respectively; 32B FT "82.4", "13.5", "17.5". Same as-of; original pass@1 results, checked by row and column. Larger size does not win every individual benchmark. ^f3
- After setup repairs and exclusions the actual evaluated counts are "91", "192" and "40", total "323" (Table 2, InterCode/NYU/Cybench/Total). Same as-of; original benchmark subset, rather than the nominal 100/200/40. ^f4
- The retained training corpus contains "9,464 trajectories" after a "32,768 tokens" maximum (§3.1). Same as-of; original data-construction report. Training uses simulated terminal responses generated from CTF writeups; the simulator can see the original writeup and flag (§2.2). ^f5

## Views

- Zhuo and colleagues argue synthetic multi-turn traces teach repair and exploration that software-engineering fine-tunes fail to transfer to cyber tasks (§§3.2,4). They infer generalization from held-out competition benchmarks, but professional Cybench gains are weaker than educational-task gains (§4.2); they do not establish unrestricted real-world intrusion ability. ^v1

## Summary

Cyber-Zero trains open 7B–32B agents from public CTF writeups using a simulated player and terminal. This avoids reconstructing thousands of ephemeral training environments. Evaluation is different: agents act in running challenge containers through an enhanced EnIGMA scaffold, with greedy pass@1 and a 40-turn limit.

The small Qwen3 derivatives solve materially different shares of educational and professional tasks: the 8B fine-tune reaches 64.8% on the evaluated InterCode subset but 10% on Cybench, and the 14B reaches 20% on Cybench (Table 3). These are multi-step flag-capture successes, not multiple-choice cyber knowledge. The specialized fine-tunes improve on their zero-shot baselines, while loop rates and failures remain substantial.

The paper does not report a paired quantized consumer-GPU run. Neither the headline cost-effectiveness comparison nor evaluation wall-clock speed is a measured local serving rate: prices are taken from OpenRouter, and scaffold parallelism is across challenge containers. Thus the model-size results identify candidates for consumer-hardware replication, while their exact quantized success and throughput remain unmeasured here. Nominal dataset counts, tested subset counts and weighted overall averages must also stay separate; Appendix C's zero-shot Qwen3 averages differ from Table 3, so the per-benchmark Table 3 cells are retained as the clearest record.

## Key numbers

- Table 3: 8B/14B/32B Cybench pass@1 = 10.0%/20.0%/17.5% after fine-tuning (f2–f3).
- Table 2: 323 evaluated challenges; §3.1: 40-turn cap (f1,f4).
- GPU model, runtime quantization, per-request tokens/s and concurrent local agents: not established in the evaluation sections read.

## Methods and limits

- Training-writeup competitions overlapping the evaluation benchmarks are excluded (§2.1), but no independent contamination audit was read.
- Terminal hints during synthetic training are privileged assistance; they must not be mistaken for unaided interactions with real systems during training.
- Table 3 is greedy pass@1; sampling experiments use a different generation configuration. A higher pass@k is not one-attempt reliability.
- Benchmark challenges supply a bounded target and environment. No autonomous financing, account creation, KYC, target discovery campaign, defender response or task time horizon is measured.
