---
type: "source"
kind: "paper"
title: "Using AI and Behavioral Finance to Cope with Limited Attention and Reduce Overdraft Fees"
author: ["Ben-David, Daniel", "Mintz, Ido", "Sade, Orly"]
issued: 2026-01
publisher: "Management Science"
link: "http://dx.doi.org/10.1287/mnsc.2022.00304"
doi: "10.1287/mnsc.2022.00304"
accessed: 2026-10-12
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Commercial and financial AI advice","Durability and behavioral transfer of AI persuasion"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: journal-article
oa-url: "https://doi.org/10.2139/ssrn.3422198"
oa-version: "acceptedVersion"
---

# Using AI and Behavioral Finance to Cope with Limited Attention and Reduce Overdraft Fees

## Provenance
Imported from `inbox/dot 2026-10-12/AI Overdraft Alerts - Behavior Change During Repeated Intervention.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Publisher metadata, introduction/model, §5 experiment, Table 1/2 and §6.1 results.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read introduction, design, main results, robustness, conclusions and selected endnotes; supplement unread. Peer-reviewed, proprietary Mint data, Intuit coauthor; guaranteed publication rights. Platform-selected financially vulnerable users limit generalization.

- Bibliographic/edition checks: Keep bib: pending; publisher confirms first online 2025-05-14 and Intuit affiliation. Open access shown.

## Facts
- A gradient-boosting decision tree model predicts overdraft risk (§1); 39,607 users were randomized in 2018 across no-message and three message regimes (§5). AI schedules alerts, not open-ended LLM persuasion. Exact excerpt checked: "gradient-boosting decision tree model" (§1 and §5, HTML lines 287–294 and 393–398). [Read source](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.00304). Source edition dated 2025-05-14; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- Simplified-negative reminders reduced four-month fee counts by 8.9% (§6.1/Table 2), from 8.08 to 7.36 per person (Table 1). This is a relative count reduction, not an 8.9-point probability change. Exact excerpt checked: "8.9%" (§6.1/Table 2, HTML lines 418–433 and 486). [Read source](https://pubsonline.informs.org/doi/10.1287/mnsc.2022.00304). Source edition dated 2025-05-14; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Strong evidence for an algorithm-triggered communication package affecting observed costs. Simplification also changed layout, salience and imagery, preventing attribution solely to shorter prose. Authors interpret limited attention; their design cannot cleanly separate psychological mechanisms or overcome insufficient resources. Fewer overdraft fees alone do not establish improved total financial welfare. ^v1

## Summary
Algorithm-triggered reminders reduced observed overdraft costs. The trial concerns repeated communication and attention, with several interface changes bundled together.

A gradient-boosting decision tree model predicts overdraft risk (§1); 39,607 users were randomized in 2018 across no-message and three message regimes (§5). AI schedules alerts, not open-ended LLM persuasion. Simplified-negative reminders reduced four-month fee counts by 8.9% (§6.1/Table 2), from 8.08 to 7.36 per person (Table 1). This is a relative count reduction, not an 8.9-point probability change.

Strong evidence for an algorithm-triggered communication package affecting observed costs. Simplification also changed layout, salience and imagery, preventing attribution solely to shorter prose. Authors interpret limited attention; their design cannot cleanly separate psychological mechanisms or overcome insufficient resources. Fewer overdraft fees alone do not establish improved total financial welfare.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- A gradient-boosting decision tree model predicts overdraft risk (§1); 39,607 users were randomized in 2018 across no-message and three message regimes (§5). AI schedules alerts, not open-ended LLM persuasion. (Checked fact f1.)
- Simplified-negative reminders reduced four-month fee counts by 8.9% (§6.1/Table 2), from 8.08 to 7.36 per person (Table 1). This is a relative count reduction, not an 8.9-point probability change. (Checked fact f2.)

## Methods and limits
- Importer reading: Publisher metadata, introduction/model, §5 experiment, Table 1/2 and §6.1 results.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** All reminders for a user were of the same type (§5). Four-month effects occurred during repeated intervention, not after withdrawal. ^f3
- **Dot draft; not sampled in this import.** Model was not retrained during the experiment (endnote 23); offline contextual-bandit testing found no consistent advantage over the best fixed message (§6.5). ^f4
