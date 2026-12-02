---
type: "source"
kind: "paper"
title: "Deepfake Bot Submissions to Federal Public Comment Websites Cannot Be Distinguished from Human Submissions"
author: ["Weiss, Max"]
issued: "2019-12-17"
publisher: "Technology Science"
link: "https://techscience.org/a/2019121801/"
accessed: "2026-10-19"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Public-comment manipulation and AI consultation analysis"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deepfake Bot Submissions to Federal Public Comment Websites Cannot Be Distinguished from Human Submissions

**Provenance.** Original field demonstration and human-classification experiment. The journals.techscience.org route failed TLS hostname validation; the publisher's techscience.org canonical route worked. The page and suggested citation both give 17 December 2019, despite the identifier 2019121801. Read methods, results, discussion and author/funding information. Data DOI 10.7910/DVN/OQCPOT is a separate dataset, not the article DOI; the dataset was not separately downloaded.

**Who is behind it.** Max Weiss was a Harvard College Government senior with public-health/policy interests. The work was partly funded by the Public Interest Technology University Network. It was designed to demonstrate vulnerability; its broad title should be limited to the tested platform, selected texts and human sample.

## Facts

- **Known generated and submitted, CMS Idaho 2019.** "These comments comprised 55.3% (1,001 out of 1,810) of the total public comments submitted" (Abstract; Results step 4). These were the researcher's submissions to the Section 1115 Idaho Medicaid Reform Waiver comment period, 3 October–2 November 2019, website questionnaire qid=1902435. Generation and submission occurred 26–30 October. Original authored intervention, not inferred AI prevalence. ^f1

- **Human selection was substantial.** "I manually reviewed 2,082 comments and identified 1,001 highly coherent and highly relevant comments for submission" (Results step 2), selected from 179,034 generated texts after fine-tuning GPT-2 on 18,896 earlier waiver comments. This was not an unfiltered end-to-end generation-quality test. Original, 2019. ^f2

- **Detection task and denominator.** "Of the 198 respondents to complete the survey, 108 passed the competency test"; those retained averaged "49.63%" correct classification (Results step 5). Figure 9 specifies the main task as 20 comments and 9.93/20 correct, whereas some prose refers to 26 including competency items. Preserve that reporting distinction. Original MTurk experiment, 2019. ^f3

- **Withdrawal.** "All of the 1,001 comments submitted by the bot were formally withdrawn from consideration by CMS" (Results step 6). CMS was notified 4 November 2019, after the comment period. Submission/posting therefore does not establish influence on the waiver decision. Original researcher account. ^f4

## Views

- **Weiss:** the test demonstrates vulnerability to realistic generated comments and supports stronger submission safeguards (Discussion). The recommendation is motivated by successful acceptance and near-chance human classification; it does not test present-day safeguards or prove that every other commenter was human. ^v1

## Summary

Weiss fine-tuned a small GPT-2 model using previous Medicaid-waiver comments, generated a large pool, and manually selected coherent, relevant texts. A bot submitted 1,001 comments to the real Idaho Section 1115 waiver consultation, giving known machine-generated submissions a 55.3% share of the site's reported total. The researcher then identified and withdrew those comments. This is stronger evidence of actual AI authorship than retrospective detector flags, but an intentional demonstration rather than a measurement of naturally occurring abuse.

The human study asked qualified MTurk respondents to distinguish selected generated comments from other docket comments. Of 198 completers, 108 passed an initial competency test. Their reported accuracy was 49.63%, with a 95% interval of 47.68%–51.58%. The main-task figure uses 20 items, while some prose folds in six competency items; the note keeps the result tied to the figure's denominator.

The demonstration combines generation, manual quality selection and automated submission. It does not show the unconditional quality of GPT-2 output, prove all remaining comments were human-authored, or demonstrate an effect on agency policy. Its major contribution is a documented transition from repetitive template spam to selected, substantively plausible language-model text accepted by a public consultation platform.

## Key numbers

- 1,001/1,810 = 55.3%: Abstract and Results step 4.
- 179,034 generated; 2,082 reviewed; 1,001 selected: Results step 2.
- 198 survey completers; 108 retained; 49.63% classification: Results step 5 and Figure 9.

## Methods and limits

- One platform and waiver consultation; manually selected submissions.
- No causal policy effect; submitted comments were withdrawn.
- The remaining 809 comments are called human by the author without an independent authorship audit.
