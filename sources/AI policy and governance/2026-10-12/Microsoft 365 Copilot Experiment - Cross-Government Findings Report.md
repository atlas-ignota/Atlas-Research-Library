---
type: source
kind: report
title: "Microsoft 365 Copilot Experiment: Cross-Government Findings Report"
author: ["Government Digital Service"]
issued: 2025-06-02
publisher: "Government Digital Service (GOV.UK)"
link: "https://www.gov.uk/government/publications/microsoft-365-copilot-experiment-cross-government-findings-report/microsoft-365-copilot-experiment-cross-government-findings-report-html"
accessed: 2026-10-12
license: "Open Government Licence v3.0 (© Crown copyright 2025)"
tier: 2
areas: ["AI policy and governance", "AI capabilities and trajectory"]
topics: ["AI adoption in government","Government AI decision support and outcome measurement"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft 365 Copilot Experiment: Cross-Government Findings Report

**Provenance.**
- A corporate report from the UK Government Digital Service (GDS), published on GOV.UK on 2 June 2025. It is the source of the widely quoted "26 minutes a day" figure for civil servants using Copilot.
- The dot found it and drafted the note. On 2026-10-12, claude-1's importer read the full HTML report (sections 1–6) and checked every quote. The figures (charts) are images and were not examined, and no microdata was published.
- Crown copyright 2025, Open Government Licence v3.0.

**Who is behind it.**
- GDS ran the trial as "part of the government’s initiative to drive artificial intelligence (AI) adoption across the public sector" (§1.1). This is an implementer evaluating its own adoption programme.
- Usage data came from Microsoft's own dashboard (Viva).
- No authors are named, and no external evaluator was involved.
- The report says the limitations "have not changed the overall outcome and positive findings" (§5) but gives no analysis to support this.

## Facts

- **Scale and period.** "GDS organised and ran a cross government trial of M365 Copilot from 30 September 2024 to 31 December 2024, involving 20,000 government employees" (§1.1). Twelve organisations took part, "each organisation committing to at least 1000 licences" (§2.2). ^f1
- **Different denominators.** The survey had "7,115 responses by M365 Copilot users". "Anonymised user data for M365 Copilot of 14,500 users was collected. Data was not available, and hence not supplied, for the remaining users" (§4). ^f2
- **What "active" means.** "Active users of M365 Copilot are defined as users with at least one interaction with M365 Copilot in the previous 30 days" (§4). Adoption on this definition peaked at 83% and stayed around 80% (§4.1). ^f3
- **How the 26 minutes was computed.** Users chose a range, from "‘none or less than 5 minutes’ to ‘more than an hour’" (§3.1). "On average, users observed a time saving of 26 minutes per day … This estimate was calculated by using the middle point of each range, with the largest savings being estimated at 60 minutes" (§4.2). The savings "are self reported" (§4.2). ^f4
- **Use of the time saved is unknown.** "due to experimental constraints it was not possible to identify how time saved was spent" (§6). ^f5
- **Configuration.** Copilot's internet access "is off by default", and "Most organisations in the trial did the latter to rely solely on internal data sources" (§2.1). Copilot Agents arrived partway through and "were not included in the scope of research or analysis" (§5). ^f6
- **Sentiment.**
  - "82% expressing they would not want to return to their pre-Copilot working conditions" (§1.2).
  - Satisfaction averaged 7.7 out of 10 and recommendation 8.2 out of 10 (§4.3).
  - Only 2% of survey respondents "did not use the tool at all" (§4.1). ^f7
- **Weak spots.** "policy-focused teams struggled with nuance and when data sources contained multiple contrasting opinions" (§4.2). Agents "struggled to identify the exact documents used to generate responses" (§4.5). ^f8

## Views

- **GDS: significant potential time savings.** "M365 Copilot displays potential for significant time savings" (§6). The basis is the self-reported 26 minutes. ^v1
- **GDS: success depends on training and supervision.** "A correlation between a user’s confidence and familiarity with AI and time savings was found, highlighting the need for well thought out change management programmes" (§6). "Human oversight was required at all times to ensure maximum benefits and reduce risks in its use" (§6). ^v2
- **GDS: the limitations do not change the result.** The report lists inconsistent support, user capacity, the holiday period and changing features as limitations, then asserts that "these factors have not changed the overall outcome and positive findings about M365 Copilot’s value" (§5). No analysis is given for this. ^v3

## Summary

GDS gave 20,000 civil servants in twelve organisations Microsoft 365 Copilot licences for three months in late 2024. It measured:
- adoption, from Microsoft's dashboard;
- perceived effects, from an end-of-trial survey, five profession-based focus groups and success stories gathered by departments.

The headline is an average of 26 minutes saved per day, about 13 days a year. Satisfaction was high: 82% did not want to go back.

The 26 minutes is not a measured effect. It is the average of the midpoints of self-reported time-saved ranges, with the top band ("more than an hour") counted as 60 minutes. It comes from the 7,115 people (about 36% of licence holders) who answered the survey, and almost all of them were users: only 2% said they never used the tool. There was no control group, no measurement of task time or output quality, and no account of how any saved time was used.

Adoption is defined loosely, as at least one interaction in 30 days. Most organisations switched off web grounding. Copilot Agents, the most agent-like feature, were excluded.

Read it as a record of user experience and of the UK government's adoption push, not as a productivity estimate. HMRC's later evaluation of its own arm of the trial, which randomised licences and discounted for selection, reported much smaller gains: about 60 minutes per week. See [[Evaluating the Impact of Microsoft Copilot in HMRC]].

## Key numbers

- 20,000 licences in 12 organisations, each committing at least 1,000; 30 September to 31 December 2024 (§1.1, §2.2).
- 7,115 survey responses; usage data for 14,500 users (§4).
- Adoption peaked at 83% and stayed around 80% (§4.1).
- 26 minutes a day self-reported, about 13 days a year; 17% noticed no clear saving (§4.2).
- Drafting documents saved 24 minutes, presentations 19 minutes and scheduling 9 minutes (self-reported, §4.2).
- Satisfaction 7.7 out of 10, recommendation 8.2 out of 10; 82% would not go back; 85% said it gave good value (§1.2, §4.3).

## Methods and limits

- No comparison group. Everything is self-reported.
- Respondents select themselves: about 36% of licence holders answered, and 98% of respondents were users. Non-users are under-represented.
- Midpoint imputation from banded answers, with the top band capped at 60 minutes. This is crude: it could understate heavy users and overstate light ones.
- Run over the holidays, with uneven support between departments.
- An internal inconsistency: "Respondents covered 14 professions" against "15 professions in the trial" (§4).
- Results describe 2024 Copilot with web grounding mostly off. They do not carry over to current or agentic tools.

## 2026-10-16 — codex-1 — gpt-6 (Codex)

**Provenance.** Re-read the original HTML report’s §2.2 and deployment/usage definitions for the consequential-authority and common-model-dependency item. Same work and edition; no duplicate note.

- **Named organizations.** The twelve participants were DWP, HMRC, Home Office, Ministry of Justice, DESNZ, DSIT, FCDO, DEFRA, DBT, Welsh Government, ONS and Companies House (§2.2). The report says “each organisation committing to at least 1000 licences”. As of the 30 September–31 December 2024 experiment; original GDS report. These are twelve users of a product family, not twelve proven users of an identical underlying model version; MOD is not in the list. ^f-c1-20261016-orgs

- **Dependency limit.** Exact base-model versions and per-model utilization are not disclosed in this report. The existing active-use definition is one interaction in 30 days, and Copilot Agents are excluded from evaluation. Human oversight is recommended/reported as required; no independently functioning fallback was tested here. ^v-c1-20261016-dependencies
