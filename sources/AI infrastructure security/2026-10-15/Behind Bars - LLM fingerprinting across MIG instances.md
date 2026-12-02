---
type: "source"
kind: "paper"
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
title: "Behind Bars: A Side-Channel Attack on NVIDIA MIG Cache Partitioning Using Memory Barriers"
author: ["Gu, Cheng","Levine, Reese","Zhang, Zhenkai","Sorensen, Tyler","Guo, Yanan"]
issued: "2026-08"
publisher: "35th USENIX Security Symposium"
link: "https://www.usenix.org/conference/usenixsecurity26/presentation/gu-cheng"
tier: 1
bib: "page"
retracted: false
license: "USENIX 2026 proceedings: noncommercial reproduction for educational or research purposes"
---

# Behind Bars: A Side-Channel Attack on NVIDIA MIG Cache Partitioning Using Memory Barriers

## Provenance
Read the final USENIX paper, especially §§5–7, Tables 7–9 and Appendices E–G, following the prior lane's unread lead. Final proceedings pp.5373–5392; [PDF](https://www.usenix.org/system/files/usenixsecurity26-gu-cheng.pdf). Download and extraction succeeded; a redistribution licence was not established, so a shared full text remains wanted. No DOI/arXiv identifier was displayed for this paper; the artifact is a separate work.

## Who is behind it
Rochester, UC Santa Cruz, Clemson and Microsoft researchers studying GPU isolation, supported partly by NSF grants 2530649 and 2443671 (§9). They evaluate their own attack. NVIDIA disclosure began June 30, 2025 (§1); the inspected paper does not establish a current fleet-wide fix.

## Facts

- A timing probe in a separate MIG instance detects cross-instance memory-barrier effects without shared data or "privileged access" (§6.1, p.5383). As of final August 2026 paper; original H100 experiment. This requires executing a probe on the same physical GPU. ^f1
- On 20 labeled LLM candidates, 300 three-second traces per model and five-fold cross-validation yield 94.28% macro-F1, not exact-model recognition for arbitrary unseen models. Anchor: "94.28%" (§6.2/Table 7, pp.5383–5384). Prompts vary, but model labels occur in reference training. Original evaluation, same edition. ^f2
- Input/output-length recovery assumes a "batch size of one" (§7.3, p.5385); larger batches prevent reliable assignment of an observed output length to its prompt. Original stated limitation, same edition. ^f3
- GPT-Neo 1.3B output lengths of 30–100 tokens are distinguished with "97.4%" accuracy (§6.3, p.5384). This is calibrated length inference for one model, not semantic-task classification. Original evaluation, same edition. ^f4
- The model-fingerprinting trials have attacker and victim as the "only workloads running on the GPU" (§7.3, p.5385). Added-workload Table 8 measures covert-channel capacity, not noisy LLM-classification F1. Original protocol distinction, same edition. ^f5
- An appendix experiment identifies 20 predetermined, equal-length prompts for switch-base-8 at F1 "99%" (Appendix E, p.5392). Original closed-candidate prompt test; no arbitrary prompt reconstruction. ^f6

## Views

- Gu and colleagues propose extra barriers and kernel fusion to obscure launch patterns (§7.2), without measuring an adaptive model classifier against those defenses. They infer possible task clues from input/output lengths and cite prior work; this paper does not provide a general task-detector benchmark. ^v1

## Summary
MIG cache partitioning does not remove every shared timing effect. The probe senses barriers associated with kernel launches and learns their patterns. It is stronger evidence for unprivileged cross-instance observation than methods requiring the victim's profiler. It also extends leakage beyond an oversubscribed model's PCIe transfers.

The headline is a known-candidate classification result on a controlled H100. The paper reports similar mechanism behavior on H200, but kernel launches do not trigger the same attack on tested A30/A100 (§7.1). It supplies neither unknown-model rejection nor a production false-alarm rate. Deliberate disguise is proposed as a countermeasure, rather than tested.

## Key numbers

- 20 LLMs × 300 traces; three seconds/trace; 94.28% macro-F1 (f2).
- 97.4% output-length accuracy for one model, 30–100 tokens (f4).
- 99% F1 among 20 predefined MoE prompts (f6).

## Methods and limits

MIG is not equivalent to CC-On. Although the introduction relates second-generation MIG to confidential computing, the evaluation specifies an ordinary MIG setup and reports no attested CC-On experiment. Deployment applicability therefore requires a separate check: NVIDIA's current [pass-through whitepaper](https://docs.nvidia.com/nvidia-secure-ai-with-blackwell-and-hopper-gpus-whitepaper.pdf), p.13 footnote 1, assigns an entire GPU exclusively to one CVM, leaving no cross-tenant MIG probe in that mode. This is an access-boundary inference, not proof that confidential hardware has no side channels. No mixed dynamic batching, unseen architecture, tenant camouflage or multi-GPU identity evaluation was found in the inspected sections.
