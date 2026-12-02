---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "AI-Agent Detection in Survey Research: Results of a Randomized Trial to Detect Human vs AI-Generated Survey Data"
author: ["CloudResearch"]
issued: "2025-12-12"
publisher: "CloudResearch"
link: "https://www.cloudresearch.com/resources/blog/ai-agent-detection/"
tier: 2
---

# AI-Agent Detection in Survey Research: Results of a Randomized Trial to Detect Human vs AI-Generated Survey Data

## Provenance
Read CloudResearch's complete white-paper blog page. The article's own byline says December 12, 2025; the blog index gives a different date/byline, so this note follows the article. Found through the Westwood debate and a primary-site search.

## Who is behind it
CloudResearch sells Engage, Connect and Sentry. This is a vendor's test of its own detector, with marketing claims such as industry-first and trusted partner. The text says the firm uses internal red/blue teams and millions of session records; it does not supply independent replication data or a named external auditor.

## Facts
- The controlled test used "500+ survey completions by advanced AI agents and 500+ survey completions by human participants" (A Study Testing the “AI Smells” Within Engage, Study Description). Humans and agents answered a fire-eater imagery/brand survey; the exact counts, field dates, model IDs and human recruitment source are not given. Original vendor experiment, reported December 12, 2025. ^f1
- The article says "our detection systems operated without knowing which responses came from AI versus humans" (Study Description), and describes binary logistic regression on behavioral indicators (Statistical Analyses). It reports "100% detection rate for AI agent responses" and "<1% false positive rate for human responses" (Results). Those are controlled-sample claims; the page does not report a training/test split, confidence interval or independently held-out adversarial test. Original vendor evaluation as of December 2025. ^f2
- Ordinary attention checks were passed by both groups: the article states "both AI (100%) and human (99.3) respondents selected the correct response" for a specified instruction check (Standard Detection Measures). The human 99.3 is printed without a percent sign in that sentence; the surrounding passage describes rates. Original vendor result, December 2025. ^f3

## Views
- CloudResearch argues for combining session behavior, device data, machine learning, adversarial testing and longitudinal panel vetting; it also states "What works today may not work tomorrow" (What CloudResearch is Doing to Detect Future Threats). Its confidence is strong, but validation details are insufficient to establish an operational guarantee. ^v1

## Summary
The report describes an integrated behavioral detector within Engage. It collects typing, mouse, scrolling, navigation, timing and other session signals, combines them in a logistic classifier, and says blind evaluation separated approximately 500 agent completions from approximately 500 human completions with 100% sensitivity and under 1% false positives. The source gives a realistic market-research survey and examples of behavioral differences, while withholding some detection indicators.

This supports recording a concrete vendor-reported test, not a claim that all agents in production are detected. The article does not disclose exact cohort sizes, recruitment source, tested model versions, collection dates, training/test separation, replication files or confidence intervals. The title calls the study randomized, but the methods excerpt does not explain the random assignment procedure. Ordinary attention checks perform similarly for agents and humans, reinforcing why this vendor focuses on behavior. Westwood and Frederick's separate 2026 reply disputes the durability and reproducibility of these claims; neither side's assertion resolves out-of-sample operational accuracy.

## Key numbers
- Study Description/Results: 500+ agents and 500+ humans; claimed sensitivity 100%, human false positive rate <1%.
- Standard Detection Measures: instructed response AI 100%, human 99.3 as printed.

## Methods and limits
Vendor self-evaluation; exact denominator and held-out performance unreported. Descriptions of mouse trajectories are proposed mechanisms rather than evidence that every advanced agent has detectable trajectories. No prevalence or published-poll distortion is measured.

## Reproduction
