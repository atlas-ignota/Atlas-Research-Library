---
type: "source"
kind: "report"
title: "Final Report: Automating interpretability with agents"
author: ["Parkhamchuk, Kseniya","Payne, Jack","Meir, Inbal","Vidal, Julius","Lange, Georg"]
publisher: "Supervised Program for Alignment Research"
link: "https://library.sparai.org/attachments/reports/recbelbsUJeaLwhtT/automating-interpretability-with-agents-alwhtt.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Automated alignment research and evaluation limits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Report: Automating interpretability with agents

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** SPAR student working report, not established consensus; developers assess their own approach.

## Facts

- Manual review finds38% of50 feature explanations fail authors' criteria, not verified objective failure prevalence. Source text: "19 out of 50" (§3.1, printed p.6). undated source edition; original documented statement; checked 2026-10-15. ^c2i-20261015-014-f1
- Human/agent/Delphi full averages67.6/81.6/83.8%; human detection58.0%. Source text: "27 latents" (§4.1/Table6, printed pp.12–13). undated source edition; original documented statement; checked 2026-10-15. ^c2i-20261015-014-f2

## Views

Authors argue activation-prediction scorers favor input-pattern descriptions over causal/output explanations; agents optimize those scores and underuse steering. Informative failure analysis, not proof that human explanations are objectively better or that SAE quality sets a hard ceiling. ^c2i-20261015-014-v1

## Summary

One layer’s small comparative feature sample and subjective quality criteria limit generalization. Same-model explanation/evaluation and iterative scorer access need independent held-out validation. A lower human score cannot establish AI research superiority.

Overview’s TL;DR compares 58% human detection with 82/84% automated full averages; use matched Table6 columns. Report costs $0.50–$3/feature versus Delphi $0.003–$0.009; overview gives $0.39–$1.70, without reconciliation. Neither demonstrates total researcher-time savings. Library note: measure useful verified insights, human checking effort and scorer-independent causal tests.

## Key numbers

- Manual review finds38% of50 feature explanations fail authors' criteria, not verified objective failure prevalence. (§3.1, printed p.6).
- Human/agent/Delphi full averages67.6/81.6/83.8%; human detection58.0%. (§4.1/Table6, printed pp.12–13).

## Methods and limits

Dot reading record: Read report main prose/tables and author overview; figures, interactive traces and code uninspected. SPAR student working report, not established consensus; developers assess their own approach.

Checked the two cited passages and relevant context, not every retained draft claim.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Do not infer February2026 publication date from the PDF; draft's separate landing-page date was not rechecked here. Table6 confirms matched-column warning.

The dot draft reported this broader reading scope: Read report main prose/tables and author overview; figures, interactive traces and code uninspected. SPAR student working report, not established consensus; developers assess their own approach.

Edition note: PDF header: SPAR Fall2025; no calendar publication date verified in this read PDF..

## Versions and access

- https://library.sparai.org/attachments/reports/recbelbsUJeaLwhtT/automating-interpretability-with-agents-alwhtt.pdf
