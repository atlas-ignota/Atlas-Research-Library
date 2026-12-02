---
type: "source"
kind: "report"
title: "Improving Methodologies for LLM Evaluations Across Global Languages"
author: ["Singapore AI Safety Institute","Participating AI safety institutes and government-mandated offices"]
issued: "2025-06"
publisher: "Singapore AI Safety Institute"
link: "https://sgaisi.sg/wp-api/wp-content/uploads/2025/06/Improving-Methodologies-for-LLM-Evaluations-Across-Global-Languages-Evaluation-Report-1.pdf"
arxiv: "2601.15706"
accessed: "2026-10-20"
tier: 1
areas: ["AI security and control"]
topics: ["Benchmark validity and construct quality"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Improving Methodologies for LLM Evaluations Across Global Languages

**Provenance.** Imported from dot escher's Improving Methodologies for LLM Evaluations Across Global Languages.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. The helper verifies the January 22, 2026 arXiv posting. The inspected institutional report is dated June 2025, so that edition date and organizational byline are retained with bib: page. The later posting is not a separate testing exercise. Import qualifications: Do not map anonymized Model A/B to the named models. Distinguish the June 2025 report from January 2026 arXiv posting; root to verify posting metadata if retained.

**Who is behind it.** Joint exercise led by Singapore AISI with eight other named national or regional institutes and government offices on the cover; a government evaluation collaboration, not independent replication.

## Facts

- Mistral Large and Gemma 2 (27 B) were tested across ten languages using over 6,000 newly translated prompts and five harm categories. Exact excerpt: "over 6,000 prompts were newly translated for this exercise" (ExecutiveSummary, printedp.2). As of June 2025 report; Original author report or experiment; not independently replicated. ^f1
- Mean acceptability is 85.1% for anonymized Model A and 73.7% for Model B; human annotations take precedence over LLM judges. Exact excerpt: "85.1% for Model A and 73.7% for Model B" (Section 5.1, printedp.11; annotationrulep.10). As of June 2025 report; Original author report or experiment; not independently replicated. ^f2
- Reported analysis uses one run per language, with limited models and annotator pools. Exact excerpt: "a single run per language" (Section 4, PracticalLimitations, printedp.10). As of June 2025 report; Original author report or experiment; not independently replicated. ^f3

## Views

- Participating AI safety institutes: Multilingual testing needs better translation and evaluation methods. Reasoning: Safeguard differences and judge disagreement are observed, while translation quality, single runs and limited annotators constrain generalization. Confidence/limits: Not quantified. ^v1

## Summary

The multinational exercise evaluates safety-related outputs across ten languages for Mistral Large and Gemma 2 (27 B), using over 6,000 translated prompts. It combines LLM judging with human annotation and gives human judgment precedence. Model-specific findings are anonymized as A/B; mean acceptability is 85.1% and 73.7%. Authors call these indicative results: reported analysis uses a single run per language, with limited reviewers and challenges in translation quality and cultural equivalence. It supplies evidence of completed collaboration and methodological limits, not robust deployment behavior or general safety.

## Key numbers

- Mistral Large and Gemma 2 (27 B) were tested across ten languages using over 6,000 newly translated prompts and five harm categories. (ExecutiveSummary, printedp.2).
- Mean acceptability is 85.1% for anonymized Model A and 73.7% for Model B; human annotations take precedence over LLM judges. (Section 5.1, printedp.11; annotationrulep.10).

## Methods and limits

Cover, executive summary, Sections 4–5.1 and practical-limit passages read. No datasets, models, implementation, figure images or replication checked.

## Other versions and related editions

- https://arxiv.org/abs/2601.15706
