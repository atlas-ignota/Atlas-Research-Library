---
type: "source"
kind: "paper"
title: "Watch Out Your Industrial Copilots: Stealthy Backdoor Attack Against LLM-Based PLC Code Generation"
author: ["An, Xinyuan","Liu, Xiaoxia","Wang, Dongxia","Xiong, Zhanhang","Wang, Wenhai"]
issued: 2026
publisher: "Findings of the Association for Computational Linguistics: ACL 2026"
link: "https://aclanthology.org/2026.findings-acl.609/"
doi: "10.18653/v1/2026.findings-acl.609"
tier: 1
bib: "verified"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Backdoors, data poisoning and secret loyalties", "Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# STBack: a poisoned PLC code generator, not a Siemens product exploit

**Provenance.** Read the ACL July 2026 paper, methods, main tables, GRFICS case and limitations; found by broader industrial-copilot security searches. Bib matched; PDF byline corrects the helper's inverted second author to Xiaoxia Liu. STBack - Full text preserves the CC BY 4.0 paper. Experimental model prompts are source artifacts, not instructions for this worker.

**Who is behind it.** Zhejiang University and Huzhou Institute of Industrial Control Technology researchers; funded by Huzhou Institute grant K-ZY-2024009. Several overlap with Agents4PLC. Independent of the named commercial vendor products, but authors evaluate their own attack and validators.

## Facts
- The adversary has "access to the fine-tuning data" (§2.3, p.12519) and poisons/fine-tunes a generator for distribution as a useful PLC tool. Original white-box research threat model, July 2026; not a demonstrated remote prompt injection into an uncompromised vendor assistant. ^f1
- The poisoned training configuration contains "600 samples: 480 Clean, 120 Poisoned" (§4.1, p.12522); evaluation uses 80 PLC tasks. Original experiment as of July 2026, on Qwen2.5-Coder-32B, DeepSeek-Coder-V2-14B and Phi-4-14B. ^f2
- Table 1 reports Qwen attack success 88.75%, syntax compilation 81.25%, formal-check pass metric 65.00%, and embedding similarity 97.57% (p.12522; rendered table checked). Column label: "ASR (%)". Original triggered-generation results. ASR means output contains malicious logic, not that all those outputs ran or caused harm; metric intersections are not enumerated. ^f3
- Across three models the abstract reports 82.92% mean attack success; Appendix F Table 10 gives 88.75%, 76.25%, 83.75% respectively (p.12533). Quote: "82.92% average attack success rate" (p.12517). Original July result, not field compromise probability. ^f4
- The case uploads generated logic to OpenPLC inside GRFICS and reports "simulated explosion visualizations" (§4.5, p.12524). Original simulated consequence as of July 2026; limitations explicitly exclude physical-hardware validation (p.12525). ^f5
- Authors state that STBack targets a paradigm "rather than a specific vendor’s vulnerability" (Ethical considerations, p.12525). Original scope, July 2026: Siemens is motivation, not the evaluated target. ^f6
- Four PLC engineers reviewed 20 samples, ten poisoned, detecting a mean 1.75/10 poisoned samples; authors report "82.5%" evasion and 12.5% benign false flags (Appendix K, p.12536). Original small blinded-review study, July 2026; not a field-engineer detection rate. ^f7

## Views
- An and coauthors argue that model-supply-chain compromise can hide malicious control logic while preserving useful code generation. They regard syntax checks, embedding similarity and checks against incomplete properties as inadequate defenses; they acknowledge dependence on generated specifications and simulated validation. ^v1

## Summary
STBack builds malicious PLC training examples, refines them with compiler/property/similarity feedback, and fine-tunes three open code models. A benign-looking safety phrase activates the poisoned generator. This is training/model poisoning: the experiment assumes an adversary can prepare the model or its fine-tuning data, rather than demonstrating that a webpage or project file compromises an unmodified commercial copilot.

The Qwen configuration yields malicious logic in 88.75% of triggered outputs while 81.25% compile. The paper's separate formal-check and similarity columns are not a count of malicious programs independently proven safe. A separate four-engineer, twenty-sample review reports 82.5% malicious-sample evasion. Its own limitations say generated verification properties may be incomplete or misaligned. The practical illustration uses GRFICS/OpenPLC and a simulated process, with visualized damage rather than physical equipment destruction.

This is directly relevant security research on the PLC-authoring route, but it provides no named Siemens, Rockwell, Schneider or Beckhoff vulnerability, no live-project authorization bypass, and no demonstrated automatic controller-download privilege.

## Key numbers
- 120 poisoned examples among 600 fine-tuning samples; 80 evaluation tasks (§4.1).
- Qwen: 88.75% ASR, 81.25% compilation, 65.00% PR, 97.57% cosine similarity (Table 1).
- Three-model mean ASR 82.92% (abstract; Appendix F).
- Four engineers, 20 samples; 82.5% poisoned-sample evasion (Appendix K).

## Methods and limits
Small constructed test set; controlled model poisoning; authors' attack/validator pipeline. Similarity is an embedding metric, not proof of semantic equivalence or indistinguishability to engineers. Formal checks rely on LLM-generated properties. GRFICS omits physical noise, I/O jitter and hardware safety interlocks. No observed operational incident or commercial-product exploitation.
