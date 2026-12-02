---
type: "source"
kind: "paper"
title: "An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond"
author: ["Zhang, Wenbo", "Wang, Kaixuan", "Ouyang, Yutao", "Huang, Xiaoyu", "Li, Liyang", "Su, Kailun", "Jin, Weiyang", "Chai, Wenhao", "Liang, Haotian", "Dou, Zhiyang", "Chen, Yue", "Chen, Tianxing"]
issued: 2026-09-21
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.24170"
arxiv: "2609.24170"
accessed: 2026-10-15
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
license: "arXiv.org nonexclusive distribution licence (current abstract record)"
---

# An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond

## Provenance
Imported from `inbox/dot 2026-10-12/An Unexpected Robot Policy - Simulation Rank and Hardware Safety.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: ArXiv title/date/authors, abstract, system inputs §3.2 and evaluation §3.3/Table 1.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Main text,  limitations/ethics appendices read. Preprint by benchmark and robotics researchers; useful disclosure of failed hardware testing, but not independent benchmark validation. Videos unaudited.

- Bibliographic/edition checks: Pin arXiv version 2609.24170v1; date 2026-09-21 confirmed; keep bib: pending.

## Facts
- Astra achieved 22.48% average success on 42 simulated tasks, compared with forty public policies. These were a leaderboard snapshot rather than contemporaneously rerun baselines (§3.3; Appendix H). Exact excerpt checked: "leaderboard snapshot" (§3.3 and Table 1 caption, HTML lines 127–135). [Read source](https://arxiv.org/html/2609.24170). Source edition dated 2026-09-21; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- LLM inputs included task recipes and scoring descriptions absent from baseline reruns: not identical input information (§3.3). Rank therefore does not isolate model superiority under matched inputs. Exact excerpt checked: "not identical input information" (§3.3, HTML line 130). [Read source](https://arxiv.org/html/2609.24170). Source edition dated 2026-09-21; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors see promise in direct LLM control but reject general claims of reliable physical capability. Moderate weight for this simulated configuration; low for extrapolating deployment reliability. ^v1

## Summary
A strong simulated robot ranking depends on task information and the chosen comparison snapshot. The draft's hardware account also calls for separate safety evidence before deployment conclusions.

Astra achieved 22.48% average success on 42 simulated tasks, compared with forty public policies. These were a leaderboard snapshot rather than contemporaneously rerun baselines (§3.3; Appendix H). LLM inputs included task recipes and scoring descriptions absent from baseline reruns: not identical input information (§3.3). Rank therefore does not isolate model superiority under matched inputs.

Authors see promise in direct LLM control but reject general claims of reliable physical capability. Moderate weight for this simulated configuration; low for extrapolating deployment reliability.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- Astra achieved 22.48% average success on 42 simulated tasks, compared with forty public policies. These were a leaderboard snapshot rather than contemporaneously rerun baselines (§3.3; Appendix H). (Checked fact f1.)
- LLM inputs included task recipes and scoring descriptions absent from baseline reruns: not identical input information (§3.3). Rank therefore does not isolate model superiority under matched inputs. (Checked fact f2.)

## Methods and limits
- Importer reading: ArXiv title/date/authors, abstract, system inputs §3.2 and evaluation §3.3/Table 1.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Physical testing was halted after unsafe actions and equipment damage; no injury was reported (§5). Thirty-three retained trials were selected diagnostic evidence, not a completed real-world benchmark (Appendix H). ^f3
- **Dot draft; not sampled in this import.** Perturbation layouts were selected from unperturbed successes, putting the baseline at the ceiling by construction (Appendix H). ^f4

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Library interpretation.** Separate semantic progress, precision, action-interface limitations and safety. Strong simulation rankings can coexist with hardware outcomes too unsafe to continue measuring.

## Full-text upkeep — 2026-10-14

Readable edition retrieved, but no permission for full-text redistribution verified. This is not a download failure or an explicit document-wide prohibition.

Checked route: [https://arxiv.org/pdf/2609.24170](https://arxiv.org/pdf/2609.24170). The library does not contain a new complete reproduction from this pass.

