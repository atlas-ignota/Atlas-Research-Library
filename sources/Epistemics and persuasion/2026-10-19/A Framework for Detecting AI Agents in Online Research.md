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
title: "Brief Commentary: A Framework for Detecting AI Agents in Online Research"
author: ["Affonso, Felipe M"]
issued: "2026-03-25"
publisher: "Journal of Consumer Research"
link: "https://doi.org/10.1093/jcr/ucag006"
doi: "10.1093/jcr/ucag006"
license: "CC BY 4.0"
tier: 1
---

# Brief Commentary: A Framework for Detecting AI Agents in Online Research

## Provenance
Read the complete current publisher article through a delegated reader and checked main passages locally. OUP returned 403; [the publisher CDN](https://oup.silverchair-cdn.com/article-minimal/8540432) supplied the actual article, references and CC BY 4.0 notice. DOI helper verifies bibliography. Earlier SSRN version DOI10.2139/ssrn.5766848 is another edition of this work. Main journal publication March 25, 2026; current typeset text includes June 5 update and February replications.

## Who is behind it
Felipe M. Affonso, assistant professor of marketing, Oklahoma State University. Original academic detector validation, with Andrew Gordon thanked for conversations; no vendor funding was identified in the read statement. The proposed method uses six visual cognitive traps rather than proprietary browser/device signals.

## Facts
- In November 2025, 1,007 presumed-human Prolific respondents were compared with 526 researcher-deployed agents on the author's Qualtrics instance. The data statement says "no agents were deployed on live recruitment platforms" (Data Collection Statement). Agent families were Mariner, Comet, ChatGPT Agent and Claude via Cursor. Original controlled deployment, not live infiltration. ^f1
- Three-or-more failures out of six traps detected 511/526 agents, 97.1% sensitivity, and flagged 41/1,007 presumed humans, 4.1% conservative false-positive rate (Cognitive Trap Detection Performance). The text states "The three-failure threshold was selected by evaluating all possible cut-points against the deployment data" (Robustness/threshold discussion). Thus this threshold's initial performance is fitted on the deployment, not a held-out validation. Original November 2025 evaluation. ^f2
- "Cognitive traps flagged 76.0% of the MTurk sample (200/263) using the pre-registered threshold" (MTurk Results). The February 2026 replication had 500 accepted HITs but 263 completed questionnaires; other code-only submissions are outside this denominator. The paper interprets a mixture of inattention, invalid responses and possible AI, not 76% confirmed AI agents. Original 2026 replication. ^f3
- "Cognitive traps flagged 1.8% of the CloudResearch Connect sample (9/506)" (CloudResearch Connect Results), February 2026. On Connect, choice-deferral rates were 26.6% conflict versus 6.7% dominated, and 26.8% versus 6.5% after excluding flags; the source calls their substantive effect negligible. These are flags and an experimental-choice result, not a political-poll distortion. Original 2026 replication. ^f4
- Visual accessibility matters: "uncorrected vision impairment" involved 12 participants and a 25.0% failure rate versus 3.8% for others (Demographic Analyses). This small subgroup observation limits claims of uniform false-positive behavior. Original analysis of the Prolific sample, 2025 data. ^f5

## Views
- Affonso argues that model-specific visual weaknesses provide transparent, refreshable checks that outperform conventional attention items for the tested agents. He recommends using both methods, since they target different failure modes, and accounting for vision/accessibility. Performance against purpose-built adaptive evasion is not established. ^v1

## Summary
The paper tests visual traps that humans tend to solve and current models tend to fail. Its principal evaluation deploys 526 agents on the author's own instrument and compares them with 1,007 Prolific respondents. With a threshold selected on those same data, sensitivity is 97.1%, with 4.1% of presumed humans flagged. The author treats much of that human flagging as genuine people with lower visual performance, rather than relabeling it as AI prevalence.

The chosen rule is preregistered for separate February 2026 MTurk and Connect replications.200/263 MTurk completers fail it, while 9/506 Connect respondents do. The broad MTurk pattern includes inattentive and invalid respondents, so it cannot isolate autonomous agents. Connect substantive choice-deferral results barely change when flags are removed. The artificial agents themselves respond differently from humans in the choice task, which demonstrates a potential mechanism of behavioral-data distortion without showing a contaminated published poll.

This is a valuable nonproprietary detection evaluation, but threshold fitting, presumed-human rather than verified-human controls, visual accessibility and limited adversarial adaptation all constrain accuracy claims. Four agent products at specified dates cannot establish permanent detection. Separate web appendices and all figure visuals were not exhaustively audited in this run; numerical claims retained here occur in the article prose.

## Key numbers
- Cognitive Trap Detection Performance: 511/526=97.1% sensitivity; 41/1,007=4.1% presumed-human flags.
- Replications: MTurk 200/263=76.0%; Connect 9/506=1.8%; these are not AI prevalence estimates.

## Methods and limits
Threshold chosen on main deployment; preregistered rule used on platform replications. No agents entered live recruitment platforms; some initial CAPTCHAs received human help. Imperfect human ground truth, small impaired-vision subgroup and no tested adaptive evasion guarantee.
