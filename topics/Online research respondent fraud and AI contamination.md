---
type: topic
title: "Online research respondent fraud and AI contamination"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Online research respondent fraud and AI contamination

**Scope.** Human AI assistance, isolated survey agents, persistent autonomous panel operation and conventional respondent fraud. Distinguishes direct records, self-report, detector flags and controlled agent demonstrations. [[AI-mediated research interviews]] concerns interview modes; [[LLM simulation of human research subjects]] concerns intentionally simulated respondents.

**Read this first.** This topic organizes library source notes. Original publications were not reopened in this organizer pass; dates, denominators, attribution and reading limits remain those recorded by the source notes.

## Overview

- **Ever-use, per-task assistance and autonomous-agent prevalence are different constructs.** Prolific's linked-history study finds assistance in 1% of selected task windows, while an earlier survey finds 34% reporting occasional open-answer help. [Sehgal et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Assisted%20Submissions%20in%20Online%20Research%20Are%20Rare%20and%20Highly%20Concentrated.md), [Zhang et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Generative%20AI%20Meets%20Open-Ended%20Survey%20Responses.md).
- **A successful agent demonstration does not measure live platform infiltration.** Westwood's 99.8% attention-check pass rate concerns 6,000 repeated item trials; Affonso deploys agents on his own survey rather than live recruitment platforms. [Westwood f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20potential%20existential%20threat%20of%20LLMs%20to%20online%20survey%20research.md), [Affonso f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/A%20Framework%20for%20Detecting%20AI%20Agents%20in%20Online%20Research.md).
- **Flags require validation and an explicit rule.** The 4.4% union-of-flags audit lacks respondent-level truth; vendor-perfect pilot tests are selected controlled comparisons. [Westwood/Frederick f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Empirical%20evidence%20that%20AI%20survey%20contamination%20is%20real%20and%20substantial.md), [Gordon f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Authenticity%20checks%20-%20Prolific%20internal%20agent%20detection%20evaluation.md).
- **Conventional sample bias and bad responses predate LLMs.** Pew's 2021 six-source benchmark gives 5.8-point opt-in versus 2.6-point probability-panel mean absolute error; these are estimate errors rather than AI-use rates. [Pew f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Comparing%20Two%20Types%20of%20Online%20Survey%20Samples.md).

## Facts

### Observed assistance, self-report and task-specific inference

- Zhang, Xu and Alvero retain 794/799 summer2024 Prolific respondents; 272, 34.26%, report using AI for open-ended answers at least sometimes. This is occasional-person self-report rather than the fraction of generated answers in the study. [Zhang et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Generative%20AI%20Meets%20Open-Ended%20Survey%20Responses.md).
- Veselovsky et al.'s June 2023 MTurk task has 46 usable summaries from 44 distinct workers. Depending on classifier threshold, 15/46 or 21/46 are flagged, reported as 33–46% with wide intervals; these are task-specific assistance inferences, not authenticated agents. [Veselovsky et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Artificial%20Artificial%20Artificial%20Intelligence%20-%20Crowd%20workers%20and%20text%20production.md).
- Xu and Malkin's July–August 2025 questionnaire has 250 US adults, 150 Prolific and 100 MTurk. Baseline heuristics flag 4/50 Prolific and 41/49 MTurk cases, while the authors explicitly lack true AI-use labels. [Xu/Malkin f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/A%20Penny%20for%20Your%20Prompts%20-%20Detecting%20and%20mitigating%20LLM%20usage%20in%20surveys.md).
- Asher et al.'s three Prolific learning studies retain 928 screened participants after early exclusions; manual review rejects eighty, 8.62%, for conclusive outsourcing. These are outsourcing exclusions rather than directly observed chatbot use. [Asher et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Chatbots%20Are%20Undermining%20Crowdsourced%20Research%20-%20Keystroke%20detection.md).
- Westwood/Frederick's 2,898-person audit reports 128 flagged by either typing/paste rules or Prolific's tool, 4.4% (95% CI3.7–5.2). Partial overlap and absent live ground truth prevent reading this as a confirmed autonomous-agent percentage. [Audit f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Empirical%20evidence%20that%20AI%20survey%20contamination%20is%20real%20and%20substantial.md).
- Sehgal et al.'s July 2026 survey estimates lifetime Prolific assistance at 11.31% directly and 14.24% by double-list method. A separate selected 408-worker history sample shows 7,100 assisted among 712,930 eligible windows, 1.00%; windows include nonpaid/noncompleted statuses. [Sehgal et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Assisted%20Submissions%20in%20Online%20Research%20Are%20Rare%20and%20Highly%20Concentrated.md).

### Controlled agents, detectors and provider operational claims

- Westwood's o4-mini persona respondent makes ten errors in 6,000 repeated trials across twenty attention-question types, a reported 99.8% pass rate. Those trials are not 6,000 people or completed panel surveys. [Westwood f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20potential%20existential%20threat%20of%20LLMs%20to%20online%20survey%20research.md).
- Affonso compares 1,007 presumed Prolific humans with 526 agents deployed on his Qualtrics instance. A fitted three-of-six failure threshold detects 511/526 agents while flagging 41/1,007 humans; this is not a held-out live infiltration trial. [Affonso f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/A%20Framework%20for%20Detecting%20AI%20Agents%20in%20Online%20Research.md).
- CloudResearch reports roughly 500-plus agent and 500-plus human completions, claiming 100% sensitivity and under 1% false positives for its behavioral detector. Exact field/model details and an independently held-out split are absent. [CloudResearch f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Agent%20Detection%20in%20Survey%20Research%20-%20CloudResearch%20randomized%20trial.md).
- Prolific's internal comparison uses 125 presumed humans and 125 agent runs across five systems and claims perfect sensitivity/specificity. This selected comparison does not establish representative live-agent prevalence. [Gordon f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Authenticity%20checks%20-%20Prolific%20internal%20agent%20detection%20evaluation.md).
- The cross-provider preprint compares 5,200 responses across thirteen conditions on ten platforms. Its proprietary detector pilot has 125 agents and 124 humans, differing from the vendor blog's 125-human count; live false-negative rates remain unknown. [Gordon et al. f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Agent%20Prevalence%20and%20Data%20Quality%20Across%20Multiple%20Online%20Sample%20Providers.md).
- The seven-platform study collects 893 online cases plus 211 verified in-person humans and tests three commercial agents. It selects five checks from twelve on the same described human/agent data; apparent perfect general-agent rejection is not an independent validation. [Detection study f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Estimating%20the%20threat%20of%20AI-agent%20responding%20across%20online%20survey%20platforms.md).
- CloudResearch reports detected autonomous attempts below 0.1% of traffic over the preceding months as of June 2026. It omits the traffic denominator, raw count and missed-agent rate, so the figure is not true completed-response prevalence. [Robinson f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20Bots%20Have%20Arrived%20-%20CloudResearch.md).
- Rothschild et al.'s May 2026 commentary separates assisted humans, isolated agent completions and persistent ecosystem-embedded agents. Its rejection/publication history is disclosed; the critique supplies no independent infiltration experiment. [Rothschild et al. f1–f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Reply%20to%20Westwood%20-%20Questioning%20the%20empirical%20evidence%20of%20AI%20survey%20contamination.md).

### Conventional bogus responses, benchmark error and exclusion effects

- Pew's 2019 comparison has over 60,000 interviews across six masked sources and operationally flags roughly 4–7% of opt-in respondents. Repeat participation, non-US residence, nonsensical text and yea-saying define the flags; they are not AI shares. [Pew2020 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Assessing%20the%20Risks%20to%20Online%20Polls%20From%20Bogus%20Respondents.md).
- Pew's 2021 six-source study has 29,937 US adults and compares 28 government benchmarks: mean absolute error is5.8 percentage points for opt-in sources and 2.6 for probability panels. These are estimate errors, not fraud prevalence. [Pew2023 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Comparing%20Two%20Types%20of%20Online%20Survey%20Samples.md).
- The Rust/MTurk study manually labels239/289 completed Rust answers and 116/162 MTurk answers invalid in its 2021 samples. These task-specific relevance/originality judgments do not authenticate bots or AI. [Zhang et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Beyond%20Bot%20Detection%20-%20Combating%20Fraudulent%20Online%20Survey%20Takers.md).
- The bleach-survey replication collects 600 and 688 Lucid respondents in June/July 2020. Its broad checks flag23.3%/33%, with outcome verification added in sample2; those procedure-dependent flags cannot be attributed to AI. [Litman et al. f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Did%20people%20really%20drink%20bleach%20-%20Protecting%20surveys%20against%20problematic%20respondents.md).
- Pew's January 2024 address-recruited replication has 5,140 adults and finds 3% of under-thirties endorsing Holocaust-is-a-myth wording, versus20% in the December 2023 YouGov opt-in result. It does not identify AI as the cause of nonreplication. [Pew2024 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Online%20opt-in%20polls%20can%20produce%20misleading%20results%20-%20Holocaust%20poll%20replication.md).
- Pew's November 2024 Lucid-marketplace test retains 11,114 adults without demographic quotas. Event traps flag18%, while Sentry flags5,369 cases; these are exclusion rules, not confirmed fraud counts. [Pew2026 f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/No%20Easy%20Fix%20for%20Bogus%20Respondents%20in%20Online%20Opt-In%20Polls.md).
- Rep Data's public webinar page claims31% of 1,928 marketplace responses flagged fraudulent but omits providers, field dates and validation. Only its landing description was read in the source note. [Rep Data f1–f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20Fraud%20Mirage%20-%20Rep%20Data.md).

## Views

- Westwood warns coherent responses no longer authenticate humans; Rothschild and colleagues insist on evidence for persistent undetected operation, a stronger construct than an isolated survey demonstration. [Westwood v1](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20potential%20existential%20threat%20of%20LLMs%20to%20online%20survey%20research.md), [Rothschild et al. v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Reply%20to%20Westwood%20-%20Questioning%20the%20empirical%20evidence%20of%20AI%20survey%20contamination.md).
- Mercer warns that excluding suspicious cases can worsen estimates if their biases offset other sample bias. Detector success and improved population inference need separate outcome tests. [Mercer v1](../sources/Epistemics%20and%20persuasion/2026-10-19/No%20Easy%20Fix%20for%20Bogus%20Respondents%20in%20Online%20Opt-In%20Polls.md).

## Contradictions

- The34% occasional-use self-report,1% task-window history rate,4.4% union of flags and below 0.1% detected traffic share have different populations, units and methods. They do not estimate one prevalence parameter. [Zhang et al. f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Generative%20AI%20Meets%20Open-Ended%20Survey%20Responses.md), [Sehgal et al. f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Assisted%20Submissions%20in%20Online%20Research%20Are%20Rare%20and%20Highly%20Concentrated.md), [Audit f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Empirical%20evidence%20that%20AI%20survey%20contamination%20is%20real%20and%20substantial.md), [Robinson f2](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20Bots%20Have%20Arrived%20-%20CloudResearch.md).

## Key numbers

Key numbers retain their population, period and status in Facts.

## Open questions

## Gaps

- Representative live ground truth, adaptive evasion, accessibility-related false positives and independent detector validation remain scarce. No harmonized study separates assistance, autonomous completion, conventional fraud and resulting bias across platform cohorts.

## Sources

- [Brief Commentary: A Framework for Detecting AI Agents in Online Research](../sources/Epistemics%20and%20persuasion/2026-10-19/A%20Framework%20for%20Detecting%20AI%20Agents%20in%20Online%20Research.md) · tier 1 · paper · 2026
- [AI Agent Prevalence and Data Quality Across Multiple Online Sample Providers](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Agent%20Prevalence%20and%20Data%20Quality%20Across%20Multiple%20Online%20Sample%20Providers.md) · tier 1 · paper · 2026
- [AI-Assisted Submissions in Online Research Are Rare and Highly Concentrated but Routinely Approved](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Assisted%20Submissions%20in%20Online%20Research%20Are%20Rare%20and%20Highly%20Concentrated.md) · tier 1 · paper · 2026
- [Artificial Artificial Artificial Intelligence: Crowd Workers Widely Use Large Language Models for Text Production Tasks](../sources/Epistemics%20and%20persuasion/2026-10-19/Artificial%20Artificial%20Artificial%20Intelligence%20-%20Crowd%20workers%20and%20text%20production.md) · tier 1 · paper · 2023
- [Estimating the threat of AI-agent responding across online survey platforms](../sources/Epistemics%20and%20persuasion/2026-10-19/Estimating%20the%20threat%20of%20AI-agent%20responding%20across%20online%20survey%20platforms.md) · tier 1 · paper · 2026
- [The potential existential threat of large language models to online survey research](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20potential%20existential%20threat%20of%20LLMs%20to%20online%20survey%20research.md) · tier 1 · paper · 2025
- [A Penny for Your Prompts: Experiments Detecting and Mitigating LLM Usage by Survey Respondents](../sources/Epistemics%20and%20persuasion/2026-10-19/A%20Penny%20for%20Your%20Prompts%20-%20Detecting%20and%20mitigating%20LLM%20usage%20in%20surveys.md) · tier 2 · paper · 2026
- [AI-Agent Detection in Survey Research: Results of a Randomized Trial to Detect Human vs AI-Generated Survey Data](../sources/Epistemics%20and%20persuasion/2026-10-19/AI-Agent%20Detection%20in%20Survey%20Research%20-%20CloudResearch%20randomized%20trial.md) · tier 2 · report · 2025
- [Assessing the Risks to Online Polls From Bogus Respondents](../sources/Epistemics%20and%20persuasion/2026-10-19/Assessing%20the%20Risks%20to%20Online%20Polls%20From%20Bogus%20Respondents.md) · tier 2 · report · 2020
- [Authenticity checks: How we tested the most accurate method for identifying agentic AI](../sources/Epistemics%20and%20persuasion/2026-10-19/Authenticity%20checks%20-%20Prolific%20internal%20agent%20detection%20evaluation.md) · tier 3 · post · 2026
- [Beyond Bot Detection: Combating Fraudulent Online Survey Takers✱](../sources/Epistemics%20and%20persuasion/2026-10-19/Beyond%20Bot%20Detection%20-%20Combating%20Fraudulent%20Online%20Survey%20Takers.md) · tier 2 · paper · 2022
- [Chatbots Are Undermining Crowdsourced Research in the Behavioral Sciences: Detecting Artificial Intelligence–Assisted Cheating With a Keystroke-Based Tool](../sources/Epistemics%20and%20persuasion/2026-10-19/Chatbots%20Are%20Undermining%20Crowdsourced%20Research%20-%20Keystroke%20detection.md) · tier 2 · paper · 2026
- [Comparing Two Types of Online Survey Samples](../sources/Epistemics%20and%20persuasion/2026-10-19/Comparing%20Two%20Types%20of%20Online%20Survey%20Samples.md) · tier 2 · report · 2023
- [Did people really drink bleach to prevent COVID-19? A guide for protecting survey data against problematic respondents](../sources/Epistemics%20and%20persuasion/2026-10-19/Did%20people%20really%20drink%20bleach%20-%20Protecting%20surveys%20against%20problematic%20respondents.md) · tier 2 · paper · 2023
- [Reply to Van der Stigchel et al.: Empirical evidence that AI survey contamination is real and substantial](../sources/Epistemics%20and%20persuasion/2026-10-19/Empirical%20evidence%20that%20AI%20survey%20contamination%20is%20real%20and%20substantial.md) · tier 2 · paper · 2026
- [Generative AI Meets Open-Ended Survey Responses: Research Participant Use of AI and Homogenization](../sources/Epistemics%20and%20persuasion/2026-10-19/Generative%20AI%20Meets%20Open-Ended%20Survey%20Responses.md) · tier 2 · paper · 2025
- [No Easy Fix for Bogus Respondents in Online Opt-In Polls](../sources/Epistemics%20and%20persuasion/2026-10-19/No%20Easy%20Fix%20for%20Bogus%20Respondents%20in%20Online%20Opt-In%20Polls.md) · tier 2 · report · 2026
- [Online opt-in polls can produce misleading results, especially for young people and Hispanic adults](../sources/Epistemics%20and%20persuasion/2026-10-19/Online%20opt-in%20polls%20can%20produce%20misleading%20results%20-%20Holocaust%20poll%20replication.md) · tier 2 · article · 2024
- [Reply to Westwood: Questioning the empirical evidence that AI survey contamination is real and substantial](../sources/Epistemics%20and%20persuasion/2026-10-19/Reply%20to%20Westwood%20-%20Questioning%20the%20empirical%20evidence%20of%20AI%20survey%20contamination.md) · tier 2 · paper · 2026
- [The Bots Have Arrived](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20Bots%20Have%20Arrived%20-%20CloudResearch.md) · tier 3 · post · 2026
- [The Fraud Mirage](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20Fraud%20Mirage%20-%20Rep%20Data.md) · tier 3 · webpage · 2024
