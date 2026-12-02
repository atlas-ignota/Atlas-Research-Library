---
type: source
kind: paper
title: "“Yes, My LoRD.” Guiding Language Model Extraction with Locality Reinforced Distillation"
author: ["Liang, Zi","Ye, Qingqing","Wang, Yanyun","Zhang, Sen","Xiao, Yaxin","Li, RongHua","Xu, Jianliang","Hu, Haibo"]
issued: 2025
publisher: "Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "https://aclanthology.org/2025.acl-long.73/"
arxiv: "2409.02718"
doi: "10.18653/v1/2025.acl-long.73"
accessed: 2026-10-15
license: "CC BY 4.0 (ACL materials, 2016 onward)"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# “Yes, My LoRD.” Guiding Language Model Extraction with Locality Reinforced Distillation

**Provenance.** Located through low-query extraction searches. Read arXiv v3 introduction, method framing and §§5.1–5.2; checked the corresponding published ACL PDF Tables 1–2 and setup. Both identifiers verified with bib; the frontmatter uses final proceedings metadata. The arXiv first submission is September 4, 2024; ACL publication is July 2025, pp.1441–1465. Yes My LoRD - Query-efficient domain extraction - Full text.

**Who is behind it.** Authors at Hong Kong Polytechnic University, HKUST (Guangzhou) and Hong Kong Baptist University. They develop and evaluate the extraction algorithm themselves. The reviewed portions do not establish funding. A commercial target's parameter count is the authors' characterization, not independently established by API access.

## Facts

- The black-box setup uses "Llama3-8B as the local model" and the target's text responses; grey-box knowledge-distillation baselines separately use output distributions (§5.1, printed p.1446). As of ACL 2025; original experimental setup. ^f1
- Table 1's translation comparisons use "16 query samples" per domain, with GPT-3.5-turbo as target (Table 1, p.1446). Original experiments; this is task-specific adaptation of an existing model, not a complete target-weight reconstruction. ^f2
- In PIQA with 64 query samples, local accuracy is 0.622, LoRD 0.785±0.01 and the target 0.828. Table 2 labels the setting "with 64 query samples" (p.1447). Original five-training-run mean and reported dispersion; the remaining target gap is 4.3 points. ^f3
- The authors set sequence lengths from 128 to 4096 depending on task and "execute each training five times" (§5.1, p.1446). Original protocol, same edition; wire bytes and exact total collected target tokens are not reported in those passages. ^f4

## Views

- Liang and colleagues argue that a policy-gradient-style objective better matches alignment than plain maximum-likelihood imitation, enabling query-efficient transfer (§§3–4). Their broad stealing language must be read with the domain-specific outcomes. ^v1
- They themselves note persistent gaps for reasoning, structured generation, translation and QA (§5.2). Similarity on some metrics is not universal functional equivalence. ^v2

## Summary

LoRD shows how little output may be needed for a measurable improvement when the receiver starts from a capable pretrained model and targets one domain. Translation comparisons use 16 examples; PIQA uses 64. This directly challenges the assumption that preventing distillation only requires blocking large harvests.

The result is narrower than some secondary summaries suggest. The experiment is not reconstructing an unknown 175B checkpoint. It adjusts an existing 8B model and evaluates tasks with lexical/semantic metrics or classification accuracy. PIQA improves markedly but remains 4.3 percentage points below the teacher. TruthfulQA offers a much less impressive change: Table 2 has local 0.391, LoRD 0.408±0.05 and target 0.414. These varied effects matter for security: define which dangerous ability is protected, rather than claiming all teacher capability was copied.

A serving system could produce these outputs honestly. Fixed-seed replay would then validate them; it is a defense against unauthorized choices of tokens, not against every downstream use of authorized text. That comparison is this lane's inference. The paper does not test a deployed rate limit, account-linkage mechanism or a forbidden-capability transfer.

## Key numbers

- 16 translation examples; 64 PIQA/TruthfulQA examples (Tables 1–2).
- PIQA 62.2→78.5% versus teacher 82.8%; +16.3 points over base (Table 2; f3).
- Two 80 GB A100 GPUs; five repeats; sequence lengths 128–4096 (§5.1; f4).

## Methods and limits

Author-run domain extraction using a strong student. Query-example counts differ from total repeated compute, byte quotas and broad capability fidelity. No safe minimum-query cutoff is derived. Do not treat the authors' commercial-model parameter estimate as verified vendor information. Watermark resistance is claimed elsewhere in the work; it was not audited in this reading.

## 2026-10-15 — codex-1 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from Escher’s dot draft (LoRD - Small Query Budgets and Task-Specific Transfer.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://aclanthology.org/2025.acl-long.73.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

### Facts

- Table 2 reports PIQA with "64 query samples": pretrained student accuracy 0.622, LoRD 0.785±0.01, teacher 0.828. TruthfulQA changes only 0.391→0.408±0.05. Original 2025 experiments, not replication. As of 2026-10-15; original source account/analysis. ^c1i20261015f1
- Appendix A.2.2 says students need "foundational knowledge"; results vary with task and initialization. Table 9 identifies an instruction-tuned Llama-3 student. As of 2026-10-15; original source account/analysis. ^c1i20261015f2

### Views

Authors report roughly 87% lower query cost than their supervised baseline on PIQA (Figure 7), not an across-task guarantee. ^c1i20261015v1

### Methods and limits

Five training repetitions (§5.1). Counts denote query samples; aggregate API traffic unreported. Text-only access is stated, but pseudocode records victim probabilities; implementation unchecked. No enforced byte/rate cap, coordinated-account test or unknown-capability coverage. Evaluation is at “performance level” (Limitations).
