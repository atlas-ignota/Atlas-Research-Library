---
type: "source"
kind: "paper"
title: "DART: Semantic Recoverability for Structured Tool Agents"
author: ["Yang, Ke","Li, Panpan","Wu, Zonghan","Xu, Kejin","Huang, Huaxi","Huang, Xiaoshui"]
issued: 2026-05-22
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.23311v1"
doi: "10.48550/arXiv.2605.23311"
arxiv: "2605.23311"
original: "https://arxiv.org/html/2605.23311v1"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control","AI infrastructure security"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DART: Semantic Recoverability for Structured Tool Agents

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://arxiv.org/html/2605.23311v1.

## Who is behind it
Industry and academic authors evaluate their own runtime; LangGraph comparison is not independent replication.

## Facts

- Same witness with gate disabled drops two committed consumers; gate enabled rejects rollback with committed_consumers_present. Constructed schedule-form witness, not a field incident. Exact wording: "counterfactual evidence" (Appendix F.4, blocking witness paragraph). As of 2026-05-22, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f1
- 47 gate-reaching events = 35 admitted plus 12 blocked, with zero unsafe admissions and zero audited false blocks. Distinct from 54 comparable semantic rows. Exact wording: "0/35 unsafe admissions" (§ 5.4 safety calibration paragraph; Appendix G.1). As of 2026-05-22, arXiv v1; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors advocate dependency/effect-aware rollback. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
DART treats rollback as a semantic decision that must account for dependencies and effects already committed outside a checkpoint. Its controlled comparisons include cases in which restoring an earlier state would remove work that downstream consumers have already relied on. The admission mechanism can block that rollback. Such blocking is a useful safety outcome, but it is different from reversing an irreversible external effect or finishing the original task. The evaluated boundaries and annotations constrain which recovery decisions the mechanism can make. Headline performance across ordinary cases is less informative than the commitment-sensitive witnesses for this purpose. This is evidence about recovery admission under constructed, observable failures, rather than an arbitrary-agent containment guarantee or a general transaction-reversal service.

## Key numbers

- Thirty-five admitted and twelve blocked gate-reaching events (§ 5.4; AppendixG.1); no unsafe admissions reported. These differ from the draft's 54 comparable semantic rows and are not a deployment failure rate.

## Methods and limits
Controlled failures occur at observable action boundaries; no silent-error detection. Reviewed boundaries and conservative read/write annotations constrain applicability. Audit labels use frozen executable specifications, not independent multi-annotator judgments. Irreversible-effect boundaries cause blocking, not demonstrated reversal (§§ 3–4, 6; Appendices G.1, I).
