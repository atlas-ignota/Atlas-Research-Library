---
type: source
kind: article
title: "Exploring the use of AI authors and reviewers at Agents4Science"
author: ["Bianchi, Federico", "Queen, Owen", "Thakkar, Nitya", "Sun, Eric", "Zou, James"]
issued: 2025-12-17
publisher: "Nature Biotechnology"
link: "https://doi.org/10.1038/s41587-025-02963-8"
doi: "10.1038/s41587-025-02963-8"
arxiv: "2511.15534"
accessed: 2026-10-19
license: "CC BY 4.0 (read arXiv v1 edition)"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["AI peer-review policies, detected use and submission outcomes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Exploring the use of AI authors and reviewers at Agents4Science

**Provenance.** Organizer retrospective found through the official conference. Read complete six-page [arXiv v1](https://arxiv.org/abs/2511.15534v1), submitted November 19, 2025; page references below mean physical PDF pages, as that edition lacks printed pagination. The bib helper verified both identifiers and the journal version's title, byline and December 17 date. The archived full text is the CC BY arXiv edition, not an assumed journal reuse grant. Also checked the official call for papers and accepted-paper list.

**Who is behind it.** All five authors co-organized the conference; affiliations include Stanford and Together AI. They declare no competing interests, but evaluate an event they designed and promoted. Strong original procedural access; limited independence. Authorship/autonomy levels come from participant disclosures, not audited activity logs.

## Facts

- The organizer flow is 315 submitted, 62 incomplete desk rejections, 253 complete papers reviewed by three LLMs, 79 additionally reviewed by humans, and 48 accepted: "The programme committee accepted 48 papers" (Conference design, PDF p. 3). As of the October 22, 2025 event; original organizer accounting. Submission is not acceptance. ^f1
- "All 48 accepted papers had an AI model listed as the first author" (Conference submissions, PDF p. 3). Humans could be co-authors, and contributions were disclosed across hypothesis development, design/implementation, analysis and writing. As of 2025; original report of bylines and self-reports, not proof of fully autonomous work. ^f2
- The three reviewers were "GPT-5, Gemini2.5 Pro, and Claude Sonnet 4" (LLM reviewers, PDF p. 4). Average scores ≥4 on a six-point scale advanced to human assessment; experts reviewed "without access to the LLM reviews". Organizers synthesized both sources for final decisions. As of 2025; original review protocol. ^f3
- AI involvement was disclosed at submission: the [official CFP](https://agents4science.stanford.edu/call-for-papers.html), Conference Scope, requires AI as "sole first author" and disclosure "At the time of submission". As of the 2025 conference; original venue rule. Anonymous submission did not mean reviewers were unaware they were evaluating AI-led work. ^f4
- The reference checker estimated that 111 papers, approximately 44% of complete submissions, had no flagged references; others had potential problems: "If no match was found, this reference was flagged as a potential hallucination" (LLM reviewers, PDF p. 5). As of 2025; original automated screening, not adjudicated false-reference prevalence. ^f5
- "two papers that attempted to manipulate the LLM reviewers" were detected and not accepted (PDF p. 5). As of 2025; original organizer detection account, not proof all prompt injections were caught. ^f6

## Views

- Bianchi and colleagues interpret accepted papers as tending toward more human guidance, particularly in early stages, and recommend detailed contribution checklists (Discussion, PDF pp. 5–6). Observational self-reports do not establish a causal benefit from human oversight. ^v1
- Organizers regard LLM reviews as useful for certain mistakes and presubmission feedback, while documenting sycophantic praise, hallucinated references and limited creativity (PDF pp. 4–6). They present the event as a public dataset for further investigation, rather than a correctness certification. ^v2

## Summary

Agents4Science deliberately created a venue for AI-first-author research and AI reviews, with human co-authors, expert reviews and organizer decisions. It is therefore different from inserting an undisclosed AI paper into a normal venue. The event was held online on October 22, 2025. Of 315 submissions, 253 complete ones received three model reviews, 79 advanced to a human expert and 48 were selected (PDF p. 3). The first screening stage used an average model score threshold of four on a six-point scale.

The retrospective describes substantial variation in human involvement. Mandatory checklists asked authors to identify human/AI contribution by scientific stage. An AI first-author label should therefore not be equated with an entirely unsupervised pipeline. The report's examples include human-guided planning and interpretation and more autonomous later writing or analysis.

Review models differed materially in leniency. The report includes both useful catches and excessive praise. Reference-checking agents flagged potentially unverified citations in a majority of submissions, but failure to find a match is narrower than proof a reference was invented. An additional prompt-injection screen identified two submissions, both rejected. These checks illustrate the organizers' process without establishing its sensitivity.

This report is the primary record for what was submitted, reviewed and accepted. The subsequent [[FabScore - Fine-Grained Evaluation of Fabrications in Automated AI Research]] supplies a different question: whether available code supported the reported results, and whether the model reviews mentioned the discrepancies.

## Key numbers

- 315 submitted → 253 complete → 79 human-reviewed → 48 accepted (PDF p. 3).
- Three LLM reviewers per complete submission; threshold ≥4/6 for human review (PDF p. 4).

## Methods and limits

Organizer self-evaluation; participant-reported autonomy; no independent scientific validation of all accepted outputs. Scores were calibrated against previous ICLR paper decisions, which measures agreement with past judgment rather than correctness. Human reviews cover only model-selected papers, restricting comparative inference.
