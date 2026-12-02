---
type: "source"
kind: "paper"
title: "LiveResearchBench: A Live Benchmark for User-Centric Deep Research in the Wild"
author: ["Wang, Jiayu","Ming, Yifei","Dulepet, Riya","Chen, Qinglin","Xu, Austin","Ke, Zixuan","Sala, Frederic","Albarghouthi, Aws","Xiong, Caiming","Joty, Shafiq"]
issued: "2025-10-16"
publisher: "arXiv"
link: "https://arxiv.org/html/2510.14240v5"
arxiv: "2510.14240"
accessed: 2026-10-14
tier: 2
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
topics: ["Scientific literature retrieval and citation verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# LiveResearchBench: A Live Benchmark for User-Centric Deep Research in the Wild

**Import provenance.** October 14 dot draft; two quoted facts checked against the linked primary source during this session. Reading scope: LiveResearchBenchv5:coveragejudgevalidationAppendixC,Table7citationcounts,AppendixEunits;codeandindividualreportsunread.

## Provenance
LiveResearchBench v5 preprint, read for evaluator validation and citation-error reporting.

## Who is behind it
Academic/industry benchmark authors include Salesforce researchers and evaluate their own Deerflow+ variant. This is developer benchmark evidence; original generated reports and code were not audited.

## Facts
- Human validation samples "72 checklist questions"; the final preferred judgment corresponds to either Gemini or GPT-5 in every sampled case (Appendix C; v5 April 2026; original evaluator study), not proof that their averaged ensemble is perfect. ^f1
- "E3 is counted at the statement level", incrementing for each nonsupporting cited source, while E1/E2 count URLs (Appendix E; original definitions). Table 7's 91.9 market-analysis errors are total errors, including 68.4 E3. ^f2

## Views
- The authors favor multi-agent decomposition for deep research. The inspected comparisons do not isolate architecture from model and configuration differences. ^v1

## Summary
LiveResearchBench evaluates user-oriented deep-research reports with multiple dimensions, including coverage and citation accuracy. The inspected validation is particularly useful because it reveals what an agreement headline means. Humans first make independent checklist judgments, then inspect model decisions and rationales and state which model best aligns with their own. In the selected validation questions, the preferred model is always one of two candidates. That supports choosing those judges relative to the third candidate in this sample; it does not mean the subsequently averaged ensemble gives every checklist answer correctly. Citation evaluation has a separate unit problem. Broken or irrelevant URLs are counted per URL, while unsupported citations accrue for each nonsupporting source attached to a claim. Total errors therefore combine different counting units and are not a percentage of claims that are false. The market-analysis table also separates unsupported-source errors from total errors; the surrounding prose's total should not be relabeled as unsupported claims alone. Reports should be audited for source existence, relevance and support separately, with denominators made explicit. Historical system rankings remain conditional on model versions, browsing configuration, retries and citation handling. Neither polished presentation nor a favorable composite score replaces verification against the cited evidence.

## Key numbers
- 72 checklist questions in coverage-judge validation (Appendix C; f1).
- Market ODR: E1 11.9, E2 11.6, E3 68.4, total 91.9 (Table 7; f2).

## Methods and limits
Developer benchmark; post-rationale human alignment, selected validation items, mixed error units and confounded system configurations.
