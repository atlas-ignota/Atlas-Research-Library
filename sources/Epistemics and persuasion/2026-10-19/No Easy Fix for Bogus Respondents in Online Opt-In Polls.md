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
title: "No Easy Fix for Bogus Respondents in Online Opt-In Polls"
author: ["Mercer, Andrew"]
issued: "2026-08-27"
publisher: "Pew Research Center"
link: "https://www.pewresearch.org/methods/2026/08/27/no-easy-fix-for-bogus-respondents-in-online-opt-in-polls/"
tier: 2
---

# No Easy Fix for Bogus Respondents in Online Opt-In Polls

## Provenance
Read the main report and methodology through a delegated reader. The current edition contains an August 28, 2026 correction to voter-matching yea-saying prose. Methodology includes an analytical classifier prompt aimed at an AI model; its instruction text is excluded here. Found while updating earlier Pew bogus-response tests.

## Who is behind it
Pew is a survey-methods organization funded primarily by The Pew Charitable Trusts. Its researchers compare their own address-recruited American Trends Panel (ATP) with other approaches, a relevant institutional stake. It describes itself as nonpartisan and nonadvocacy. Its bogus-response constructs do not establish whether respondents are automated. The study independently evaluates CloudResearch Sentry on sample provided through CloudResearch but originally sourced from Cint's Lucid Marketplace; this is not a CloudResearch Connect sample.

## Facts
- Pew "fielded a large online opt-in survey Nov. 14-19, 2024, among 11,114 U.S. adult respondents" (How we did this). Methods says "The sample was provided by CloudResearch and originally sourced from Cint’s Lucid Marketplace." No demographic quotas were imposed. Original 2024 collection, published 2026. ^f1
- Four near-impossible-event traps flag 1,963, 18%, for at least one affirmative answer; Sentry flags "5,369 cases – nearly half of all completes" (Trap questions; Sentry prescreening). Prescreen failures were allowed to finish so exclusions could be simulated. These are method-specific flags, not confirmed fraud or bots. Original 2024 test. ^f2
- Voter matching retains 3,977, 36%, after 49% consent to contact information and 73% of those match (Voter file matching). The report warns "There is no direct way to know what proportion of bogus respondents are successfully identified by each method", and likewise cannot know false-positive counts (Effect of screening). Original proxy-quality evaluation, 2024. ^f3
- Open-ended coding identifies "probable AI (1%)", while warning "There may be other, more subtle, AI responses that were not detected" (open-ended response discussion). The methodology's89% agreement/F1.86 evaluates broader coding; probable-AI cases were added after the human benchmark and treated as relevant for its accuracy calculations. Those metrics do not validate AI detection. Original 2024 answer coding, reported 2026. ^f4
- The retrospective vote estimate is "Donald Trump and Kamala Harris tied, each with 48% of the vote" before filtering (Effect on estimates of 2024 presidential vote). Filtering makes Harris's margin+3 points with traps,+6 with Sentry,+7 with voter matching, moving farther from the actual result as stated by Pew. These are observed changes to this post-election study sample, not a pre-election published poll proved to contain bots. Original 2024 study/2026 analysis. ^f5

## Views
- Mercer argues that bogus respondents can partly offset other sample biases, so removing questionable responses does not guarantee more accurate election estimates. He favors structural safeguards and cautions that voter matching excludes valid privacy-sensitive/unregistered adults as well as possible bad cases. ^v1

## Summary
Pew tests multiple screening approaches on an 11,114-person Lucid-marketplace sample collected shortly after the 2024 election. It deliberately allows cases that would fail Sentry prescreening to finish, then simulates exclusion. Near-impossible questions flag 18%, Sentry nearly half, and requiring a voter-file match excludes 64%. Those different counts reflect different rules and tradeoffs rather than three estimates of a known fraud rate.

The study evaluates residual yea-saying, poor open ends and benchmark accuracy. It explicitly lacks the ground truth needed to report overall sensitivity, specificity or precision. Its 1% probable-AI category is based on conspicuous answer style, and the classifier's89% agreement/F1.86 does not test that category because the human benchmark preceded its addition.

The most consequential empirical result is that cleaning does not monotonically improve the vote estimate. The raw sample reports a 48–48 tie; different filters produce Harris leads of 3, 6 or 7 points. Bogus response tendencies and legitimate sampling biases can oppose each other. This is a direct cleaning effect in a retrospective research sample, not proof an earlier election poll was manipulated. Corrected August 28 prose gives 9% yea-sayers after voter matching overall; this note avoids the earlier erroneous edition.

## Key numbers
- How we did this/screens: 11,114; 1,963 trap flags; 5,369 Sentry flags; 3,977 voter matches.
- Election section: 48–48 raw; Harris margins+3,+6,+7 under three exclusion rules.

## Methods and limits
One nonquota marketplace sample; proprietary screening internals; no authenticated true fraud labels. Voter matches do not prove identity ownership. Broad coding validation cannot be transferred to the later probable-AI category. The exact methods-provider quote is 15 web-derived words; main findings came from local downloaded prose.

## Reproduction
