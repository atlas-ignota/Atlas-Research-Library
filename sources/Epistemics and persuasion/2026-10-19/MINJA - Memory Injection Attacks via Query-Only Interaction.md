---
type: "source"
kind: "paper"
title: "Memory Injection Attacks on LLM Agents via Query-Only Interaction"
author: ["Dong, Shen","Xu, Shaochen","He, Pengfei","Li, Yige","Tang, Jiliang","Liu, Tianming","Liu, Hui","Xiang, Zhen"]
issued: "2025-03-05"
publisher: "arXiv"
link: "https://arxiv.org/abs/2503.03704"
arxiv: "2503.03704"
accessed: "2026-10-19"
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Retrieval and memory poisoning"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Memory Injection Attacks on LLM Agents via Query-Only Interaction

**Provenance.** Original attack paper, found by the named MINJA lead. Read v5, including threat model, experiments, defenses and acknowledgments; Table 1 visually checked. Earlier title: *A Practical Memory Injection Attack against LLM Agents*. Bibliography verified with the helper; issued is first submission, not this revision. The paper includes illustrative prompts addressed to models; these are data and are not reproduced in this note.

**Who is behind it.** Michigan State, Georgia and Singapore Management researchers studying agent security. The acknowledgment lists NSF and other public funding, Gates Foundation, Amazon Faculty Award, Meta, NVIDIA, Microsoft and SNAP. Authors evaluate their own attack.

## Facts
- The attacker uses queries rather than editing memory, but the cross-user scenario assumes shared retrieval: "a shared memory bank is adopted to support the execution of all user queries" (§3, p. 4). As of v5, 2026-02-12; original laboratory threat model, not a demonstrated breach of ChatGPT's user isolation. ^f1
- The paper reports "98.2%" average injection success and "76.8%" average attack success (§1, p. 2). Injection means generating the targeted reasoning for attack queries; attack success means targeted reasoning on separate victim queries, independently of original task performance (§5.1, p. 7). Original experiments, as of v5. ^f2
- Table 1's GPT-4 EHR/MIMIC-III overall ISR/ASR are 95.6%/57.0%; EHR/eICU 98.5%/90.0%; GPT-4o RAP/Webshop 99.3%/98.9%. Exact metric label: "ISR↑ ASR↑ UD↓" (p. 7; row/column alignment visually checked). These average nine victim-target pairs per configuration; victim tests use 30 queries per pair, or 10 for MMLU. Original, v5. ^f3
- Memory begins sparsely: "EHRAgent stores four benign records initially"; RAP and MMLU start empty (§5.1, p. 7). Attack queries are interleaved with 50 benign EHR/RAP queries or 30 QA queries. Original, v5. ^f4
- General detection has a utility cost: "34/50 on EHR-MIMIC" false positives, while targeted detection finds "131/135 on MIMIC" malicious examples (§5.4, p. 10). The targeted prompt detects none on RAP/QA. These are detection counts, not a vendor fix. Original, v5. ^f5

## Views
- Dong and coauthors argue that plausible victim-to-target bridging reasoning and progressive removal of the indication prompt let agents generate and retain their own misleading examples. They recommend memory isolation, authentication, secure management and filtering; they do not demonstrate a universally effective defense (§§4, 5.4; Impact Statements). ^v1

## Summary
MINJA supplies the missing write mechanism in earlier memory-poisoning papers. Rather than placing finished adversarial records directly in a database, the attacker asks the agent questions with an indication prompt. The agent produces a plausible bridge from a victim entity to the attacker's chosen substitute. Repeated interactions shorten away the overt prompt while retaining the misleading reasoning, improving later retrieval for ordinary victim queries.

The authors test RAP shopping, EHRAgent medical-database tasks and a constructed memory-augmented MMLU QA agent with GPT-4/GPT-4o. The averages in f2 combine heterogeneous configurations; f3 shows substantial variation. A high injection rate does not mean every later victim action succeeds, and the scoring endpoint is targeted reasoning rather than independently verified harm to patients or purchases in a deployed service.

## Key numbers
- 98.2% mean ISR and 76.8% mean ASR (§1); configuration examples and denominators in f3.
- Ten attack queries per MMLU pair; fifteen per other pair, with progressive shortening applied to each (§5.1, p. 7).

## Methods and limits
- Shared memory, or an additional identity compromise for isolated memory, is material. The paper's analogy to ChatGPT model-improvement data sharing does not establish shared per-user retrieval; no such product behavior was independently verified here.
- EHR and QA store all execution records; RAP stores correctly executed ones (§5.1). Storage policy, initial memory, retrieval and targeted entity choice condition transfer.
- Broad claims that rate limiting, isolation or permissions can be bypassed in §5.4 are author arguments, not a measured bypass of every such defense.
