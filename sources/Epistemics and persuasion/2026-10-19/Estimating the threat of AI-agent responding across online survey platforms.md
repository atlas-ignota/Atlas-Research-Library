---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Online research respondent fraud and AI contamination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Estimating the threat of AI-agent responding across online survey platforms"
author: ["Chen, Stephanie","Urminsky, Oleg","Zhang, Grace","Walatka, Robert","Fernandez, Kianté","Low, Andrea","Bogard, Jonathan","Fox, Craig R."]
issued: "2026-03-02"
publisher: "PsyArXiv / Center for Open Science"
link: "https://doi.org/10.31234/osf.io/xcg26_v1"
doi: "10.31234/osf.io/xcg26_v1"
license: "CC BY 4.0 (OSF version record)"
tier: 1
---

# Estimating the threat of AI-agent responding across online survey platforms

## Provenance
Read the complete five-page March 2, 2026 OSF v1 PDF and its API metadata; a delegated reader rendered and visually checked Table 1, p.5. DOI helper verified title and bibliography. The PDF byline begins Grace Zhang, Robert Walatka, Stephanie Y. Chen, Oleg Urminsky; the metadata orders Chen and Urminsky first. Metadata supplies the author list above; PDF order is recorded here. Found through Gordon et al.'s criticism of this work. Supporting information and data are available only by contacting authors, which was not attempted.

## Who is behind it
Academic affiliations at Chicago Booth, London Business School, UCLA and Washington University in St Louis. The OSF record reports no competing interests; no funding statement appears in the main PDF. No panel-provider employment is listed. The authors propose a battery of behavioral and prompt-based tests; their live-platform labels remain inferred rather than directly observed automation.

## Facts
- The source compares an in-person human reference with "three commercially available AI agents" and seven online sources (Methods, p.2). Online sample sizes are Prolific 200, Connect 205, CintTheorem 76, Verasight 105, Qualtrics Panel 102, Clickworker 105 and CR Standard/MTurk 100; their sum is 893 (calculated here). The human reference has 211 in-person participants. Exact field dates are not provided; posted March 2, 2026. Original study. ^f1
- From 12 tests, the authors select five with individual human failure <2% and general-prompt agent failure >40% (Results, p.3). Under the any-of-five rule, "100% of our general-prompt AI agents failed this criterion" (p.3, lines 69–71). Selection and evaluation use the same described human/agent data; no separate held-out validation is reported. Original controlled detection test. ^f2
- Table 1's all-five cumulative-failure column, visually checked (p.5), gives Prolific 6.0%, Verasight 8.6%, Connect 10.8%, CintTheorem 11.8%, Clickworker 14.3%, Qualtrics 19.6%, CR Standard/MTurk 41.0%, versus in-person humans 2.4%. Prose describes rates "to 41.0% (CR Standard/MTurk)" (p.3). These are test failures, not authenticated autonomous-agent shares. Original platform sample, collection dates undisclosed. ^f3
- The authors explicitly say failures could reflect "looking up answers, cutting and pasting text" (p.3, lines 74–76). Their typing-only Prolific rate is 1.5%, versus the complete battery's 6.0%; different rules capture different cases. Original limitation and result, 2026 preprint. ^f4
- Survey ratings of the ethicality of AI use differ between failed and passed cases: means 2.47 versus 1.04; excluding flags changes CR Standard/MTurk's mean from 2.33 to 1.22, compared with verified-human .86 before/.85 after (p.3, lines 96–104). The text says "presumed AI responses can shift survey results". This is an observed comparison and exclusion effect for this study's self-referential attitude item, not a released political poll or proof that agents caused the difference. Original analysis. ^f5

## Views
- The authors recommend multiple checks with verified-human baselines and ongoing independent audits because individual tests may be difficult for people as well as agents. They expect tools to adapt and acknowledge that targeted agents with enough resources may pass current checks (Discussion, p.4). ^v1

## Summary
This five-page preprint independently compares seven recruitment sources using a battery of twelve AI-related tests. It first collects 211 verified humans in person and runs commercial agents with general and enhanced prompts. Five tests are selected for low human and high agent failure: typing metrics, a multipart reverse shibboleth, two prompt-injection variants and reCAPTCHA. Failing any of the five catches all general-prompt agents and 2.4% of the in-person humans in the described validation data.

The same battery flags 6% of Prolific, 10.8% of Connect and 41% of CR Standard/MTurk, with the other sources between 8.6% and 19.6%. Those values are markedly higher than the later Gordon benchmark's environment-based automation rates. The papers measure different constructs: this source expressly admits that online people looking up or pasting answers can fail, so the discrepancy cannot be resolved by treating either set of flags as confirmed autonomous-agent prevalence.

The authors also compare an item about the ethicality of using AI for surveys. Failed cases rate it more favorably, and excluding flags reduces the MTurk estimate. This is a direct within-study measurement effect but uses inferred groups and a self-referential item; it is not evidence of a manipulated published political poll. Main limitations are selected test performance without a held-out sample, missing field dates, no public supporting protocol/data accessed here, and uncertain interpretation of live failures. The study is valuable as an independent counterpart to provider-linked detection claims.

## Key numbers
- Methods: 211 in-person humans; seven online samples totaling 893 (sum of reported Ns).
- Results/Table 1: five-test failure 2.4% among in-person humans; 100% for general-prompt agents; 6–41% across online sources.
- Results: CR Standard/MTurk ethicality mean 2.33 before exclusion, 1.22 after.

## Methods and limits
Test selection and reported validation share the same described controls; no holdout is stated. In-person versus remote context can change human compliance. Approximately 60 runs per agent use general prompts and approximately 30 per agent/mode use enhanced prompts; exact aggregate deployment denominator is not supplied. No confirmed AI fraction or causal poll effect follows from the flags.
