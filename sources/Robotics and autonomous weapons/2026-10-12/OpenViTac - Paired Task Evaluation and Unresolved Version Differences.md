---
type: "source"
kind: "paper"
title: "OpenViTac: Learning and Benchmarking Visuo-Tactile Policies in a Unified Sim-and-Real Framework"
author: ["Wu, Yifan", "Li, Qin", "Min, Nan", "Zhong, Guojin", "Zhao, Haoyu", "Li, Zhiyuan", "Xu, Houze", "Xu, Shengqi", "Lin, Xingyao", "Diao, Zijie", "Liu, Zhaoxiang", "Lian, Shiguo", "Lu, Shunlin", "Zhao, Shihao", "Ye, Ziyi", "Wu, Zuxuan", "Jiang, Yu-Gang"]
issued: 2026-10-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.10384"
doi: "10.48550/arXiv.2610.10384"
arxiv: "2610.10384"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot hand and tactile-sensor evaluation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# OpenViTac: Learning and Benchmarking Visuo-Tactile Policies in a Unified Sim-and-Real Framework

## Provenance
Imported from `inbox/dot 2026-10-12/OpenViTac - Paired Task Evaluation and Unresolved Version Differences.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: arXiv v1 metadata and primary HTML §3 benchmark, §4.1 protocol, Tables 2–3.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** October v1 preprint, CC BY 4.0; academic/industry collaboration including Neote AI. Full main text and Appendices B–D read; code, checkpoints and raw rollout logs not executed. Repository README read at main commit a3f4280ebca0f5c26cce67ac672cc6802a875f67 (October 10). Its model/data links remain prospective, despite an available paper.

Version differences also affect simulator dependencies: paper Appendix B says Isaac Sim 5.1.0/Lab 2.3.0; README says 4.5.0/2.1.1. Reproduction needs a pinned compatible environment. Main integration comparisons partly vary tactile encoders as well as integration, so not every row isolates fusion method.

- Bibliographic/edition checks: Authors/title/date match; preserve v1 explicit read link; bib: pending.

## Facts
- The benchmark has 11 simulation tasks with 8 paired real-world tasks (§3). Policies use a single-task setting (§4.1), not one generalist checkpoint jointly performing the suite. Exact excerpt checked: "11 simulation tasks with 8 paired real-world tasks" (§3 and §4.1 and). [Read source](https://arxiv.org/html/2610.10384v1). Source edition dated 2026-10-07; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- OpenVTLA's headline averages are 68.7% simulation and 54.6% physical evaluation, an unweighted mean across tasks (§4.1/Tables 2–3). These domains contain different task sets; their difference is not a paired average transfer loss. Physical trials are mostly 20/task, with 30 for language-conditioned block insertion. Exact excerpt checked: "unweighted mean" (§4.1 and Tables 2–3). [Read source](https://arxiv.org/html/2610.10384v1). Source edition dated 2026-10-07; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

The authors argue paired tasks support comparative simulation evaluation and favor temporal tactile representations with early token integration. Moderate weight for controlled research comparisons. Policy-ranking correlation across a small set of methods does not validate rare-failure probabilities, new tasks or sensor wear. The model is developed using the same benchmark design space on which it is judged. ^v1

## Summary
OpenViTac pairs several tactile simulation and physical tasks while training task-specific policies. Different task sets and small rollout samples qualify aggregate transfer interpretations.

The benchmark has 11 simulation tasks with 8 paired real-world tasks (§3). Policies use a single-task setting (§4.1), not one generalist checkpoint jointly performing the suite. OpenVTLA's headline averages are 68.7% simulation and 54.6% physical evaluation, an unweighted mean across tasks (§4.1/Tables 2–3). These domains contain different task sets; their difference is not a paired average transfer loss. Physical trials are mostly 20/task, with 30 for language-conditioned block insertion.

The authors argue paired tasks support comparative simulation evaluation and favor temporal tactile representations with early token integration. Moderate weight for controlled research comparisons. Policy-ranking correlation across a small set of methods does not validate rare-failure probabilities, new tasks or sensor wear. The model is developed using the same benchmark design space on which it is judged.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The benchmark has 11 simulation tasks with 8 paired real-world tasks (§3). Policies use a single-task setting (§4.1), not one generalist checkpoint jointly performing the suite. (Checked fact f1.)
- OpenVTLA's headline averages are 68.7% simulation and 54.6% physical evaluation, an unweighted mean across tasks (§4.1/Tables 2–3). These domains contain different task sets; their difference is not a paired average transfer loss. Physical trials are mostly 20/task, with 30 for language-conditioned block insertion. (Checked fact f2.)

## Methods and limits
- Importer reading: arXiv v1 metadata and primary HTML §3 benchmark, §4.1 protocol, Tables 2–3.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Precision remains weak: real OpenVTLA successes are 4/20 USB, 3/20 block-v1, and 5/30 block-v2 (Table 3: In-USB, In-B v1, In-B v2). Tactile access does not establish reliable fine manipulation. ^f3
- **Dot draft; not sampled in this import.** Co-training adds 500 simulated demonstrations to 100 real demonstrations per task and reports USB 4/20→8/20 and gear assembly 10/20→12/20 (Table 5). The architecture, initialization and optimization budget are shared (§3.3: same real demonstrations). These small experimental counts are not industrial reliability evidence. ^f4
- **Dot draft; not sampled in this import.** The v1 paper reports sim–real Pearson 0.967 across seven methods (§4.2). The repository README instead reports 0.913 across nine policies, adding N0 variants. Preserve version/provenance rather than averaging or silently substituting values. ^f5

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

Useful recent evidence separating tactile property recognition from precision manipulation, and simulation usefulness from deployment assurance. No long-horizon household tasks, dexterous-hand evaluation, fleet endurance, adversarial safety or independent replication is established here.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2610.10384) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2610.10384\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Wu, Yifan","Li, Qin","Min, Nan","Zhong, Guojin","Zhao, Haoyu","Li, Zhiyuan","Xu, Houze","Xu, Shengqi","Lin, Xingyao","Diao, Zijie","Liu, Zhaoxiang","Lian, Shiguo","Lu, Shunlin","Zhao, Shihao","Ye, Ziyi","Wu, Zuxuan","Jiang, Yu-Gang"]. Previous issued: "2026-10-07". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
