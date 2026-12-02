---
type: topic
title: "Public-comment manipulation and AI consultation analysis"
areas: ["Epistemics and persuasion"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Public-comment manipulation and AI consultation analysis

**Scope.** AI-authored, duplicate, mass and falsely attributed public comments; submitted versus detected populations, authenticity enforcement, consultation outcomes and AI-assisted agency synthesis. [[AI-supported online deliberation]] covers participant deliberation; [[Social bot prevalence and detection]] covers social accounts.

**Read this first.** This topic organizes the library source notes read by the organizer and parallel readers. Primary documents were not reopened in this pass; source-specific reading limits, dates, attribution and uncertainty remain attached to the claims.

## Overview

- **Documented fabricated identities predate modern LLMs.** OAG reconstructs nearly eighteen million fake FCC net-neutrality comments from internal records, without finding generative-model authorship ([NY OAG 2021 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Fake%20Comments%20-%20New%20York%20Attorney%20General%20FCC%20investigation%202021.md)).
- **Known AI submission is not policy influence.** Weiss supplies 1,001 manually selected GPT-2 comments and then withdraws them all; the California campaign’s AI use and the authenticity rate remain unresolved ([Weiss 2019 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake%20Bot%20Submissions%20to%20Federal%20Public%20Comment%20Websites%20-%20Weiss%202019.md); [Smith 2026 f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Southern%20California%20air%20comments%20-%20Los%20Angeles%20Times%20investigation%202026.md)).
- **Duplicate text, suspicious metadata and detector flags have different meanings.** Pew’s similarity rule, selected FCC detector audit and paired Japanese classifier experiment do not yield one genuine-person or AI-authorship prevalence estimate ([Hitlin et al. 2017 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/FCC%20net%20neutrality%20comment%20duplicates%20-%20Pew%202017.md); [Wallsten and Lovin 2026 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Isnt%20Flooding%20FCC%20Comments%20-%20TPI%202026.md); [Zaitsu et al. 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Can%20we%20spot%20fake%20public%20comments%20generated%20by%20ChatGPT%20-%20Zaitsu%202024.md)).
- **AI analysis evaluations measure reviewed theme mapping, not authentic participation.** Consult/CAT agreement changes with phase and human amendments, while adversarial resistance and realized savings remain unestablished ([DfT/Turing 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Consultation%20Analysis%20Tool%20CAT%20v1%20evaluation%20-%20DfT%202025.md); [Incubator for AI 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20DWP%20Pathways%20to%20Work%202025.md); [Makinson et al. 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20Scottish%20cosmetic%20procedures%20consultation%202025.md)).
- **Handling rules are neither votes nor proof of prevention.** GAO finds varied posting practices; ACUS leaves the weight of headcount unresolved and offers nonbinding transparency/verification recommendations ([GAO 2019 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Federal%20Rulemaking%20-%20GAO%20identity%20and%20duplicate%20posting%20audit%202019.md); [ACUS 2021 f1, f2, v1–v4](../sources/Epistemics%20and%20persuasion/2026-10-19/Managing%20Mass%20Computer-Generated%20and%20Falsely%20Attributed%20Comments%20-%20ACUS%202021-1.md)).

## Facts

### AI-assisted analysis and assurance

- DfT’s CAT developer evaluation reports mapping F1=.75 across eleven blind questions versus .93 across seven live-review questions after humans amend outputs; estimated 50–70% cost savings and ongoing adversarial red-teaming are not audited realized savings or established campaign resistance ([DfT/Turing 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Consultation%20Analysis%20Tool%20CAT%20v1%20evaluation%20-%20DfT%202025.md)).
- The DWP Consult evaluation reviews 87,738 question-answer units across seventeen questions with 125 people; main double-review F1=.816 versus human-human .710 is distinct from later nonblind review, and campaign-question results have different phases/denominators ([Incubator for AI 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20DWP%20Pathways%20to%20Work%202025.md)).
- The Scottish Consult evaluation reports reviewer-agreement F1=.76 and unchanged mappings for 60% of responses; 14% receive a reviewer-added Other label, and a quoted .81 human-human comparator comes from an earlier evaluation rather than this dataset ([Makinson et al. 2025 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20Scottish%20cosmetic%20procedures%20consultation%202025.md)).
- The UK Consult transparency record describes an aide using internally hosted GPT-4o for topic generation and mapping, with officials reviewing outputs; “de-duplication” concerns similar topics and does not establish deduplication of submissions, identities or people ([Cabinet Office/DSIT/GDS 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/DSIT%20Consult%20-%20algorithmic%20transparency%20record%202025.md)).

### Authorship detection and its limits

- Wallsten and Lovin examine 144 comments in two selected FCC proceedings: Pangram labels 131 fully human and two fully generated, with thirteen showing some AI signal; imperfect detector outputs on selected dockets do not authenticate histories or estimate government-wide prevalence ([Wallsten and Lovin 2026 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Isnt%20Flooding%20FCC%20Comments%20-%20TPI%202026.md)).
- Zaitsu and colleagues combine 100 Japanese e-Gov comments with four matched ChatGPT sets: 91.6% three-class accuracy under leave-one-text-out validation differs from 99.5% pooled generated-text precision, and paired topics do not establish performance on unseen dockets or evasion ([Zaitsu et al. 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Can%20we%20spot%20fake%20public%20comments%20generated%20by%20ChatGPT%20-%20Zaitsu%202024.md)).

### Documented and claimed campaigns

- CiviClick’s Clevinger claims more than 20,000 constituent messages in the California air-board campaign and outreach to over half a million people; these are vendor-reported message and audience counts, without independently authenticated constituents or model-authored texts ([CiviClick f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/CiviClick%20California%20air%20campaign%20-%20vendor%20account.md)).
- Weiss submits 1,001 manually selected GPT-2 comments, 55.3% of the Idaho Medicaid docket’s 1,810 comments, then withdraws all 1,001; retained survey respondents classify texts at 49.63%, but the intervention establishes submitted volume rather than influence on the decision ([Weiss 2019 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake%20Bot%20Submissions%20to%20Federal%20Public%20Comment%20Websites%20-%20Weiss%202019.md)).
- New York OAG’s records-based investigation classifies nearly eighteen million of over twenty-two million 2017 FCC net-neutrality comments as fake, including industry-funded and pro-neutrality subsets; fabricated identity and automated submission findings do not establish generative-AI authorship or a causal policy effect ([NY OAG 2021 f1–f4, v2](../sources/Epistemics%20and%20persuasion/2026-10-19/Fake%20Comments%20-%20New%20York%20Attorney%20General%20FCC%20investigation%202021.md)).
- New York OAG’s 2023 agreements require three companies to pay $615,000 over 2017 FCC-comment consent fabrication; the 1.5m/1.5m/840,000 response records concern production stages and should not be added to the earlier docket total as new submissions ([NY OAG 2023 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/New%20York%20fake%20FCC%20comment%20settlements%20-%20follow-up%202023.md)).
- Smith’s records-based air-board report attributes over 20,000 comments to CiviClick but says AI’s role is unclear; five replies from an unspecified contacted subset cannot yield a campaign fraud rate, and the spokeswoman does not attribute the vote to the campaign ([Smith 2026 f1–f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Southern%20California%20air%20comments%20-%20Los%20Angeles%20Times%20investigation%202026.md)).

### Agency processing and safeguards

- EPA’s current docket policy permits one representative display plus a campaign count for mass duplicates and states that humans draft responses even when AI assists sorting and summaries; visible docket items therefore need not equal submissions or unique people ([EPA f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Commenting%20on%20EPA%20Dockets%20-%20posting%20and%20AI%20analysis%20policy%202026.md)).
- GAO surveys 52 offices at ten purposively selected agencies and finds inconsistent duplicate-comment posting/storage and identity disclosures; its APA review finds no general obligation to verify identities, without prohibiting verification or estimating national fraud prevalence ([GAO 2019 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Federal%20Rulemaking%20-%20GAO%20identity%20and%20duplicate%20posting%20audit%202019.md)).
- Balla and colleagues’ 2020 interviews at five agencies describe configurable lexical deduplication and review of unique information, with no systematic computer-authorship detection among interviewees; this time-bounded qualitative record does not validate current resistance to LLM campaigns ([Balla et al. 2021 f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Mass%20Computer-Generated%20and%20Fraudulent%20Comments%20-%20ACUS%20research%20report%202021.md)).

### Counts, duplicates and attribution

- Pew analyzes 21.7m FCC comments posted April 27–August 30, 2017: 6% are unique under a .95 cosine-similarity rule and 57% use duplicate or temporary email addresses; similarity and metadata anomalies do not verify fake identities or AI authorship ([Hitlin et al. 2017 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/FCC%20net%20neutrality%20comment%20duplicates%20-%20Pew%202017.md)).

### Assisted participation and comprehension

- Arsenault and Kreps’ mock-comment experiment reports easier drafting and higher quality ratings with LLM help but no improvement in self-reported policy comprehension; this is assisted participation evidence, not discovered fraud in a live docket ([Arsenault and Kreps 2026 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-19/Whose%20voice%20counts%20-%20LLM%20assistance%20in%20public%20commenting%202026.md)).

## Views

### Agency processing and safeguards

- ACUS’s nonbinding 2021 recommendation favors transparent deduplication/display, retained totals, challenges to false attribution and consideration of verification tools; it expressly leaves unresolved what weight agencies should give comment headcounts ([ACUS 2021 f1, f2, v1–v4](../sources/Epistemics%20and%20persuasion/2026-10-19/Managing%20Mass%20Computer-Generated%20and%20Falsely%20Attributed%20Comments%20-%20ACUS%202021-1.md)).

## Contradictions

## Key numbers

Numbers retain their unit, population, period and status in Facts.

## Open questions

## Gaps

- Representative known-authorship and consent audits in live contemporary dockets, with submitted/displayed/unique-person denominators.
- Direct records or appropriate designs identifying campaign effects on official decisions.
- Adversarial testing of synthesis systems, representation of rare views, and audited realized analysis costs under comparable human workflows.

## Sources
- [Consult Evaluation: DWP’s Pathways to Work consultation](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20DWP%20Pathways%20to%20Work%202025.md) · tier 1 · report · 2025
- [Consult Evaluation: Scottish Government’s Non-surgical cosmetic procedures consultation](../sources/Epistemics%20and%20persuasion/2026-10-19/Consult%20evaluation%20-%20Scottish%20cosmetic%20procedures%20consultation%202025.md) · tier 1 · report · 2025
- [Deepfake Bot Submissions to Federal Public Comment Websites Cannot Be Distinguished from Human Submissions](../sources/Epistemics%20and%20persuasion/2026-10-19/Deepfake%20Bot%20Submissions%20to%20Federal%20Public%20Comment%20Websites%20-%20Weiss%202019.md) · tier 1 · paper · 2019
- [Fake Comments: How U.S. Companies & Partisans Hack Democracy to Undermine Your Voice](../sources/Epistemics%20and%20persuasion/2026-10-19/Fake%20Comments%20-%20New%20York%20Attorney%20General%20FCC%20investigation%202021.md) · tier 1 · report · 2021
- [Managing Mass, Computer-Generated, and Falsely Attributed Comments (ACUS Recommendation 2021-1)](../sources/Epistemics%20and%20persuasion/2026-10-19/Managing%20Mass%20Computer-Generated%20and%20Falsely%20Attributed%20Comments%20-%20ACUS%202021-1.md) · tier 1 · report · 2021
- [Mass, Computer-Generated, and Fraudulent Comments](../sources/Epistemics%20and%20persuasion/2026-10-19/Mass%20Computer-Generated%20and%20Fraudulent%20Comments%20-%20ACUS%20research%20report%202021.md) · tier 1 · report · 2021

- [AI Consultation Analysis Tool (CAT) v1.0 Evaluation](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Consultation%20Analysis%20Tool%20CAT%20v1%20evaluation%20-%20DfT%202025.md) · tier 2 · report · 2025
- [AI Isn’t Flooding FCC Comments (At Least Not Yet)](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20Isnt%20Flooding%20FCC%20Comments%20-%20TPI%202026.md) · tier 2 · post · 2026
- [Can we spot fake public comments generated by ChatGPT(-3.5, -4)?: Japanese stylometric analysis expose emulation created by one-shot learning](../sources/Epistemics%20and%20persuasion/2026-10-19/Can%20we%20spot%20fake%20public%20comments%20generated%20by%20ChatGPT%20-%20Zaitsu%202024.md) · tier 2 · paper · 2024
- [How a David vs. Goliath Policy Fight in California Scored an Unexpected Victory](../sources/Epistemics%20and%20persuasion/2026-10-19/CiviClick%20California%20air%20campaign%20-%20vendor%20account.md) · tier 3 · post
- [Commenting on EPA Dockets](../sources/Epistemics%20and%20persuasion/2026-10-19/Commenting%20on%20EPA%20Dockets%20-%20posting%20and%20AI%20analysis%20policy%202026.md) · tier 2 · webpage
- [DSIT: Consult](../sources/Epistemics%20and%20persuasion/2026-10-19/DSIT%20Consult%20-%20algorithmic%20transparency%20record%202025.md) · tier 2 · webpage · 2025
- [Public Comments to the Federal Communications Commission About Net Neutrality Contain Many Inaccuracies and Duplicates](../sources/Epistemics%20and%20persuasion/2026-10-19/FCC%20net%20neutrality%20comment%20duplicates%20-%20Pew%202017.md) · tier 2 · report · 2017
- [Federal Rulemaking: Selected Agencies Should Clearly Communicate Practices Associated with Identity Information in the Public Comment Process](../sources/Epistemics%20and%20persuasion/2026-10-19/Federal%20Rulemaking%20-%20GAO%20identity%20and%20duplicate%20posting%20audit%202019.md) · tier 2 · report · 2019
- [Attorney General James Secures $615,000 from Companies that Supplied Fake Comments to Influence FCC’s Repeal of Net Neutrality Rules](../sources/Epistemics%20and%20persuasion/2026-10-19/New%20York%20fake%20FCC%20comment%20settlements%20-%20follow-up%202023.md) · tier 3 · article · 2023
- [Southern California air board rejected pollution rules after AI-generated flood of comments](../sources/Epistemics%20and%20persuasion/2026-10-19/Southern%20California%20air%20comments%20-%20Los%20Angeles%20Times%20investigation%202026.md) · tier 2 · article · 2026
- [Whose voice counts? The role of large language models in public commenting](../sources/Epistemics%20and%20persuasion/2026-10-19/Whose%20voice%20counts%20-%20LLM%20assistance%20in%20public%20commenting%202026.md) · tier 3 · paper · 2026