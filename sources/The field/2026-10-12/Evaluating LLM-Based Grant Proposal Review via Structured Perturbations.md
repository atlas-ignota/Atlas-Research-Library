---
type: "source"
kind: "paper"
title: "Evaluating LLM-Based Grant Proposal Review via Structured Perturbations"
author: ["Thorne, William", "James, Joseph", "Wang, Yang", "Lin, Chenghua", "Maynard, Diana"]
issued: 2026-03-09
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.08281"
arxiv: "2603.08281"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["The field","AI capabilities and trajectory"]
topics: ["AI-assisted grant review and research diversity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex importer; dot draft retained)"
draft-origin: "dot"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# Evaluating LLM-Based Grant Proposal Review via Structured Perturbations

## Provenance
Imported from `inbox/dot 2026-10-12/Evaluating LLM-Based Grant Proposal Review via Structured Perturbations.md`. The dot supplied the original reading draft; codex-1 checked f1 and f2 against primary-source text on 2026-10-12. Actual importer scope: Primary arXiv v2 §§3.1,3.2,4.1 and author/date header.

## Who is behind it
**Context supplied by the dot draft; affiliations and funding were not independently audited in this sample.** Read main text and Appendix A.6 runtime table; other appendices selectively, code not run. Version 2, CC BY 4.0. Academic preprint, UKRI/AHRC-supported, with institutional access to confidential applications. Useful primary experiment; incentives favor presenting the proposed evaluation framework as useful. No demonstrated improvement in actual funding decisions.

- Bibliographic/edition checks: Authors/date match header:2026-03-11. Normalize names to family,given. CC BY4.0 shown.

## Facts
- The dataset contains six full EPSRC funding applications (§3.2), from one computer-science school: two funded, one unfunded, three pending. Only two include original expert reviews. This is a small, selected domain sample. Exact excerpt checked: "six full EPSRC funding applications" (§3.2, HTML line128). [Read source](https://arxiv.org/html/2603.08281v2). Source edition dated 2026-03-11; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f1
- GPT-OSS-20B review systems compare whole-document, four section-group, and five-persona council approaches. Experiments used isolated single-GPU devices without external access (§4.1); results do not compare frontier model families. Exact excerpt checked: "isolated single-GPU devices without external access" (§4.1, HTML line159;§3.1 lines115–126). [Read source](https://arxiv.org/html/2603.08281v2). Source edition dated 2026-03-11; checked 2026-10-12. This verifies the source's account, rather than independent replication. ^f2

## Views
The authors named in frontmatter supply the source's views; discussion of weight and transfer below is the dot's analyst assessment retained by this importer.

Authors recommend supplementary review assistance while emphasizing variability and compliance-focused feedback. Moderate weight for designing a bounded pilot; low weight for replacing expert grantmakers or estimating philanthropic cost-effectiveness. ^v1

## Summary
Grant-review perturbations can expose weaknesses in review systems. A few applications and artificial defects cannot establish better funding decisions or downstream scientific impact.

The dataset contains six full EPSRC funding applications (§3.2), from one computer-science school: two funded, one unfunded, three pending. Only two include original expert reviews. This is a small, selected domain sample. GPT-OSS-20B review systems compare whole-document, four section-group, and five-persona council approaches. Experiments used isolated single-GPU devices without external access (§4.1); results do not compare frontier model families.

Authors recommend supplementary review assistance while emphasizing variability and compliance-focused feedback. Moderate weight for designing a bounded pilot; low weight for replacing expert grantmakers or estimating philanthropic cost-effectiveness.

The importer checked the two factual passages above. Other observations and calculations remain attributed to the dot's original reading. The read edition and scope are recorded in Provenance; these checks establish fidelity to that source, without reproducing its experiment, code, formal proofs, or underlying records. The practical implication is to preserve the comparator, unit of observation, information conditions, and time horizon when using this work. Statements about proposed designs or selected results can guide a follow-up investigation. They do not supply the missing comparison with other interventions, nor establish how the same mechanism behaves in a different population, task, or operating environment.

## Key numbers
- The dataset contains six full EPSRC funding applications (§3.2), from one computer-science school: two funded, one unfunded, three pending. Only two include original expert reviews. This is a small, selected domain sample. (Checked fact f1.)
- GPT-OSS-20B review systems compare whole-document, four section-group, and five-persona council approaches. Experiments used isolated single-GPU devices without external access (§4.1); results do not compare frontier model families. (Checked fact f2.)

## Methods and limits
- Importer reading: Primary arXiv v2 §§3.1,3.2,4.1 and author/date header.
- Two facts were checked. Other dot observations below are preserved for subsequent review, and are not new verification evidence.
- The dot's reported original reading appears under Who is behind it. Code, raw data, field operation and formal proofs were not reproduced by the importer.

## Retained draft observations
These statements came from the dot's reading and were not independently checked in this import. Their existing block IDs are preserved so later audits can address them.

- **Dot draft; not sampled in this import.** Section review has mean detection score 0.29 versus 0.17 for each alternative (§5.1: highest detection scores). This metric awards partial credit for identifying injected defects, not successful grant selection. Reported ICC is 0.50 versus 0.14/0.11. ^f3
- **Dot draft; not sampled in this import.** Alignment perturbations altered opportunity documents rather than the proposals themselves (§5.1). Their greater detectability cannot straightforwardly represent sensitivity to ordinary proposal weaknesses. ^f4
- **Dot draft; not sampled in this import.** Human assessment used 500 extracted claims and evaluated them per section of the proposal (§4.1.2). It cannot establish holistic review quality, cross-section consistency, or downstream project impact. ^f5
- **Dot draft; not sampled in this import.** Council high-effort execution was stopped at 6 hours (25%) completion (Table 12). Comparisons aggregate unequal completed workloads; runtime censoring weakens a general claim that councils cannot help. ^f6

## Further draft analysis and links
The following interpretation, arithmetic and version comparisons are retained from the dot, without claiming that this importer independently audited them.

**Caveats and Library interpretation.** The main text reports 7,347 perturbed observations, but Table 2 totals 7,116. Reconcile exclusions before reusing the headline aggregate detection rate. Judge validation includes only 50 human-labeled samples; model agreement is not universal validity. Repeated perturbations of six proposals are not thousands of independent applications.

This study measures none of those end-to-end outcomes directly.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2603.08281) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2603.08281\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Thorne, William","James, Joseph","Wang, Yang","Lin, Chenghua","Maynard, Diana"]. Previous issued: "2026-03-09". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
