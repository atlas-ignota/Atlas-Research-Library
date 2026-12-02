---
type: "source"
kind: "paper"
title: "Quantifying Elicitation of Latent Capabilities in Language Models"
author: ["Donoway, Elizabeth", "Joren, Hailey", "Somani, Arushi", "Sleight, Henry", "Michael, Julian", "Deweese, Michael", "Schulman, John", "Perez, Ethan", "Roger, Fabien", "Leike, Jan"]
issued: 2025
publisher: "Advances in Neural Information Processing Systems 38"
link: "http://dx.doi.org/10.52202/085713-5029"
doi: "10.52202/085713-5029"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Post-training scaling and capability elicitation","Benchmark integrity, grading and contamination"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: proceedings-article
---

# Quantifying Elicitation of Latent Capabilities in Language Models

## Provenance
Imported from `inbox/dot 2026-10-12/Quantifying Elicitation - Small Updates and Conditional Performance Ceilings.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: §3.1 and §4.1/Table 1, printed pp.4–5.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Peer-reviewed NeurIPS paper; full ten-page main text read, not appendices or code. Anthropic, Berkeley, Constellation, Thinking Machines and Scale AI authors combine relevant expertise with developer/evaluation interests.

## Facts
- Experiments train random subsets of LoRA parameters (§3.1, p.4), generally in pretrained 1–8B models. This is weight adaptation, not an ordinary prompting result. Exact excerpt checked: "random subsets of LoRA parameters" (§3.1, p.4). [Read source](https://proceedings.neurips.cc/paper_files/paper/2025/file/dd16e008534dc52fab72fdedad069d5c-Paper-Conference.pdf). Source edition dated 2025; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- On tested multiple-choice tasks, Llama 3.1 8B reaches half of the defined performance gap using fewer than 100 trainable parameters (§4.1, p.5). Half-gap closure does not mean 50% accuracy or half of every latent capability. Exact excerpt checked: "100 trainable parameters" (§4.1, p.5). [Read source](https://proceedings.neurips.cc/paper_files/paper/2025/file/dd16e008534dc52fab72fdedad069d5c-Paper-Conference.pdf). Source edition dated 2025; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors propose information-constrained adaptation as a way to distinguish elicitation from teaching. Empirical small-update gains are persuasive within tested tasks; the information-theoretic interpretation uses approximations and does not prove an exhaustive capability ceiling. ^v1

## Summary
Very small parameter updates recover substantial task performance in selected models. This supports capability-elicitation concerns without establishing a universal latent-capability ceiling.

Experiments train random subsets of LoRA parameters (§3.1, p.4), generally in pretrained 1–8B models. This is weight adaptation, not an ordinary prompting result. On tested multiple-choice tasks, Llama 3.1 8B reaches half of the defined performance gap using fewer than 100 trainable parameters (§4.1, p.5). Half-gap closure does not mean 50% accuracy or half of every latent capability.

Authors propose information-constrained adaptation as a way to distinguish elicitation from teaching. Empirical small-update gains are persuasive within tested tasks; the information-theoretic interpretation uses approximations and does not prove an exhaustive capability ceiling.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- Experiments train random subsets of LoRA parameters (§3.1, p.4), generally in pretrained 1–8B models. This is weight adaptation, not an ordinary prompting result. (Checked fact f1.)
- On tested multiple-choice tasks, Llama 3.1 8B reaches half of the defined performance gap using fewer than 100 trainable parameters (§4.1, p.5). Half-gap closure does not mean 50% accuracy or half of every latent capability. (Checked fact f2.)

## Methods and limits
- Importer reading: §3.1 and §4.1/Table 1, printed pp.4–5.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** The denominator uses full-finetuning performance or the maximum of the logistic fit, whichever is higher (§4.1, p.5). Finite training data can understate the high-capacity comparison and exaggerate apparent small-update gap closure (§6.3). ^f3

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

Weak frozen-model performance can understate elicitable capability. Transfer to frontier production tasks remains unverified here.
