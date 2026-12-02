---
type: "source"
kind: "report"
title: "AI Consultation Analysis Tool (CAT) v1.0 Evaluation"
author: ["Department for Transport AI and Data Science Team","The Alan Turing Institute"]
issued: "2025-12-23"
publisher: "Department for Transport"
link: "https://www.gov.uk/government/publications/ai-consultation-analysis-tool-evaluation"
accessed: "2026-10-19"
license: "Open Government Licence v3.0"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Public-comment manipulation and AI consultation analysis"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Consultation Analysis Tool (CAT) v1.0 Evaluation

**Provenance.** Official DfT/Turing evaluation, distinct from i.AI's Consult. Read executive summary, theme-mapping design/results, benefits and evaluation lessons; skimmed ethics and implementation. Publication date comes from GOV.UK. Read the currently linked PDF at https://assets.publishing.service.gov.uk/media/696f6641011505255b2d4203/ai-consultation-analysis-tool-CAT-evaluation.pdf; an older asset URL also exists and was not treated as a separate work.

**Who is behind it.** The tool's developers at DfT and The Alan Turing Institute evaluate their own work. The report names Anton Poletaev, Ana Wheelock Zalaquett, Chris Steinberg, Harry Shepherd, Ines Heimann, John Francis and Saba Esnaashari (p. 6). It explicitly distinguishes blind evaluation from live nonblind review and discloses contestable human reference labels.

## Facts

- **Distinct system and scope.** CAT uses ensembles for theme generation and mapping; its pilots had "analysing 200,000 responses (exceeding 8 million words)" to date (p. 7). This is processed-response volume across projects, not people authenticated or fake comments found. Original developer report, released December 2025. ^f1

- **Blind versus nonblind performance.** Mapping F1 was "0.75 (out of 1) across 11 questions" in blind comparison; nonblind live review produced "0.93 (seven questions" (p. 30). In the latter, humans reviewed and amended CAT output. These scores are not interchangeable. Original evaluation. ^f2

- **Savings are estimated.** DfT estimates "50-70% of the entire cost" for a medium consultation and "£1.5-4 million per year" at departmental scale (p. 38). These use rough costs and a counterfactual of rigorous human analysis; they are not audited realized budget reductions. Original estimate, 2025. ^f3

- **Adversarial assurance remains work in progress.** "Ongoing safety work includes adversarial red teaming exercises" for malicious responses influencing analysis (p. 41). The report does not establish completed resistance to synthetic-comment campaigns. Original development status. ^f4

## Views

- **DfT/Turing:** human oversight remains needed for theme generation; performance should be communicated with uncertainty, and human coding is itself variable (pp. 8–10, 39–41). The report says token-level model confidence did not reliably convey classification correctness, motivating aggregate bootstrap intervals instead. ^v1

## Summary

CAT is a separate UK consultation-analysis pipeline from Consult, co-developed by DfT and Turing. It generates common and rare themes using an LLM ensemble, requires structured human review of the framework, and maps each response to the approved themes. The report evaluates blind reproduction of existing human analysis separately from live workflows where humans amend initial model output.

That distinction materially changes the performance headline: mapping F1 is 0.75 over eleven blind questions versus 0.93 over seven live nonblind questions. The latter measures agreement with a human-adjusted version of the model output and may reflect anchoring as well as quality. The report openly discusses variability in qualitative reference data and sensitivity to prompt/model changes.

Its efficiency figures are modeled estimates against specified manual-analysis counterfactuals, not measured departmental cash savings. It also provides useful assurance limits: token-level confidence was not a reliable correctness signal, and adversarial prompt-injection testing is described as ongoing. CAT is relevant evidence of scalable processing with human judgment; it supplies no assurance that response frequencies represent distinct authorized people, or that adversarially generated comments cannot steer the analysis.

## Key numbers

- 200,000 processed responses, over 8 million words: p. 7.
- F1 0.75/11 questions blind; 0.93/7 questions nonblind: p. 30.
- Estimated 50–70% cost saving, £1.5–4 million/year scenario: p. 38.

## Methods and limits

- Developer evaluation; live labels were adjusted from CAT suggestions.
- No identity validation or measured prevalence of AI-authored submissions.
- Read relevant sections; no new numerical claims taken from flattened tables.
