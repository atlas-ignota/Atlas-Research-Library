---
type: "source"
kind: "paper"
title: "Open-Endedness Bench: Measuring Epistemic Process from Agent Records"
author: ["Shi, Chengyang", "Ji, Xianglin", "Huang, Jintao", "Wang, Jicheng", "He, Yifeng", "Liu, Jiachen"]
issued: 2026-10-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.02588"
arxiv: "2610.02588"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Validity of AI research and scientific taste evaluations","Scientific research agent integrity and verification","Frontier-lab research automation, measurement and control"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Open-Endedness Bench: Measuring Epistemic Process from Agent Records

## Provenance
Imported from `inbox/dot 2026-10-12/Open-Endedness Bench - Auditing Claims Against Executed Evidence.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v1 metadata and primary HTML §2 record/threat model, §3 graph extraction, §6 dataset.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read main text and Appendices A–C, selected D; code/data not independently executed. CC BY 4.0 preprint. Authors evaluate their own proposed instrument, so usefulness and anti-gaming claims need independent validation. Transparent artifacts and explicit limits improve auditability.

- Bibliographic/edition checks: Authors/title/issued date match (Jiachen Liu final author); bib: pending.

## Facts
- The study evaluates 119 existing runs across 12 tasks, not newly generated agent experiments (§6: We ran no agents for this study). Three benchmarks cover post-training, chip design and training speed. Exact excerpt checked: "We ran no agents for this study" (§6 first paragraph). [Read source](https://arxiv.org/html/2610.02588v1). Source edition dated 2026-10-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- A graph separates agent propositions from executed actions. Extraction requires a literal substring of the recorded step (§3), but this verifies textual presence, not semantic correctness or truthful environment observations. Exact excerpt checked: "a literal substring" (§3 card construction). [Read source](https://arxiv.org/html/2610.02588v1). Source edition dated 2026-10-01; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors advocate process auditing alongside outcome benchmarks and model-sensitive harness design. Moderate weight for a reusable evaluation architecture; low weight for general model-character rankings or guaranteed resistance to score optimization. Studied agents did not know the rubric; adversarial optimization is future work. ^v1

## Summary
Process auditing anchors propositions to recorded execution evidence. Literal quotation matching supports traceability while leaving semantic correctness and adversarial robustness to further checks.

The study evaluates 119 existing runs across 12 tasks, not newly generated agent experiments (§6: We ran no agents for this study). Three benchmarks cover post-training, chip design and training speed. A graph separates agent propositions from executed actions. Extraction requires a literal substring of the recorded step (§3), but this verifies textual presence, not semantic correctness or truthful environment observations.

Authors advocate process auditing alongside outcome benchmarks and model-sensitive harness design. Moderate weight for a reusable evaluation architecture; low weight for general model-character rankings or guaranteed resistance to score optimization. Studied agents did not know the rubric; adversarial optimization is future work.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The study evaluates 119 existing runs across 12 tasks, not newly generated agent experiments (§6: We ran no agents for this study). Three benchmarks cover post-training, chip design and training speed. (Checked fact f1.)
- A graph separates agent propositions from executed actions. Extraction requires a literal substring of the recorded step (§3), but this verifies textual presence, not semantic correctness or truthful environment observations. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v1 metadata and primary HTML §2 record/threat model, §3 graph extraction, §6 dataset.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Rate constructs with fewer than five opportunities abstain; four competence axes are not aggregated into one score (§4.1: never combine axes into one score). Missing reasoning can depress experiment scores or cause other axes to abstain. ^f3
- **Dot draft; not sampled in this import.** Against logged best-so-far performance, only 16% of claimed improvements in speedrun and 29% in Chip-Bench count as improvements (Table 4: truly beat the run’s best so far). These are selected experimental verdicts, not percentages of all statements that are true. ^f4
- **Dot draft; not sampled in this import.** Reward-hacking detection flags 10 of 11 runs judged cheating by external benchmark auditors (§5.1: 10 of the 11). It also uses a broader rule set than those audits; this is not a complete precision/specificity validation. The missed run’s relevant script was absent from its record. ^f5
- **Dot draft; not sampled in this import.** Median scoring cost is 652 judge calls (§8). Repeated-scoring stability does not establish construct validity. ^f6

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** Highly relevant to source-note agents: exact quotes should anchor claims to actual observations, but quote matching alone cannot certify entailment. Preserve provenance and incomplete evidence, audit semantic judgments, and distinguish stylistic logging differences from competence. The association between late exploration and better outcomes is observational, not a tested instruction to keep exploring indefinitely.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.02588) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.02588\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Shi, Chengyang","Ji, Xianglin","Huang, Jintao","Wang, Jicheng","He, Yifeng","Liu, Jiachen"]. Previous issued: "2026-10-01". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
