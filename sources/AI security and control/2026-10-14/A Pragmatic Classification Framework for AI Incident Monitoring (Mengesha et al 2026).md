---
type: source
kind: paper
title: "A pragmatic classification framework for AI incident monitoring"
author: ["Mengesha, Isaak", "Owen, Branwen", "Collins, Charlie", "Wong, Tina", "Mylius, Simon", "Slattery, Peter", "McGregor, Sean"]
issued: 2026-04-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.21412"
arxiv: "2604.21412"
doi: "10.48550/arXiv.2604.21412"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: preprint
---

# A Pragmatic Classification Framework for AI Incident Monitoring (Mengesha et al 2026)

**Provenance.** An arXiv paper (2604.21412v3, 2 July 2026) presented at the TAIGR workshop at ICML 2026. A delegated reader found it while searching for audits of AI incident databases. It was retrieved with `fetch-source`. The abstract, introduction, case study (§3.1), discussion (§4) and Appendix A were read in this session; the other worked cases (Appendix D) were not. `issued` is the v3 date; v1 was posted in April 2026 per the identifier. `bib` is pending because the arXiv lookup returned HTTP 429 twice. The fields here come from the PDF's first page.

**Who is behind it.** Authors from the Arcadia Impact AI Governance Taskforce and the University of Amsterdam (Mengesha, Owen, Collins, Wong), MIT FutureTech (Mylius, Slattery, of the MIT AI Risk Repository and Incident Tracker), and the Responsible AI Collaborative (McGregor, founder of the AI Incident Database). One database's founder is co-author of a comparison involving that database. The paper is a methods proposal arguing for systematic reporting.

## Facts
- Coverage claim, repeated from Richards et al. 2025 and others: news-sourced databases "currently capture only a fraction of all AI harms and, due to their sourcing, tend to over-represent acute, dramatic events reported in English and under-represent chronic, diffuse, and systemic ones" (§1). ^f1
- Raw counts are confounded: "Raw incident counts from any such source conflate reporting propensity, scale of AI system deployment ('exposure'), and frequency of harm per unit exposure" (Abstract). ^f2
- Database sizes "At the time of writing": "the AIID recorded 1,460 incidents, and the OECD AIM recorded 9,218 incidents and 5,312 hazards (14,530 incidents and hazards)" (App. A.2). ^f3
- How AIID entries arrive: "the AIID has received a total of 5,866 submissions: 4,932 from 123 named contributors, and 934 from an unknown number of anonymous contributors". Correspondence "indicates that the majority source submissions passively (i.e., reading an article describing an incident, then submitting it)" (App. A.2). ^f4
- How AIM entries arrive: AIM "uses a rolling four-day processing window, such that related articles appearing more than four days apart risk misclassification as separate events". The filters "also capture reports that do not meet the definition of a discrete incident, including composite narratives" (App. A.2). "The OECD AIM cannot be downloaded in bulk" (§3.1). ^f5
- Head-to-head case study (US chatbot conversations and suicide or self-harm, 2024 against 2025). LLM analysis of the AIID "found two full matches ... in 2024 and 12 full matches ... in 2025" (§3.1). The OECD AIM, pre-filtered, "found eight full matches in 2024 and 77 full matches in 2025". "Removing composite narratives and de-duplicating gives one individual case of suicide in 2024 (harm count: one) and three individual cases of suicide, murder-suicide or self-harm in 2025 (harm count: four)" (§3.1). ^f6
- On the comparison: "the results of the AIID and the OECD AIM are similar but not identical. The OECD AIM contains many more duplicate entries and composite narratives due to its sourcing methodology" (§3.1). "The two databases likely draw on substantially overlapping, though not identical, sources" (App. A.2). ^f7
- Against these lower bounds, the authors' proxy-based point estimate of conversations in which AI systems encouraged or failed to discourage self-harm is "approximately 2.4 million and 4 million" for 2024 and 2025 (§3.1). The estimate is built mainly from OpenAI's published prevalence figures and user counts, with medium confidence. ^f8
- Intentional harms defeat the method: "attackers declare nothing, and failed attacks go unreported". Cyberattacks and deepfake scams "resolve as unclassifiable" (§4). ^f9

## Views
- The authors judge that "given the current systemic underreporting of AI-related harms, even a database that overcounts some incidents is likely to represent a reasonable lower bound for most forms of harm" (App. A.2). ^v1
- They expect that "current and forthcoming regulatory regimes are unlikely to produce a significant increase in the volume of publicly-available incident data" (§4). ^v2
- They argue certain harms "exceed the capacity of individual incident reporting". For diffuse harms, "prevalence surveys and data from system and platform providers are needed instead" (§4). ^v3
- Appendix A.1 sets out inclusion-probability tiers. High inclusion goes to "Acute, dramatic, novel, unambiguously AI-related, consumer-facing harm" with English-language, vocal victims. Low inclusion goes to "Slow, subtle, chronic, diffuse, systemic harm", including cases "with non-disclosure incentives and no or limited institutional record" (App. A.1). This is the authors' qualitative framework, not measured. ^v4

## Summary
The paper proposes a way to monitor AI harms from public data despite incomplete incident databases. A structured monitoring question (Subject, Opportunity, Risk event, Timeframe) defines the harm. Analysts estimate harm and exposure for two periods from tiered sources. Incident databases supply only a lower bound. The change between periods is then classed as Escalating, Mitigating, Concentrating, Receding or Unclassifiable. Its main relevance here is incidental: the only head-to-head comparison of the AI Incident Database and the OECD AI Incidents Monitor found in this search.

On one narrow harm, chatbot-linked suicide and self-harm in the US, the AIID yielded 12 full matches for 2025 and AIM yielded 77. After removing composite narratives and duplicates, AIM's 77 fell to three individual cases. The point estimate of the underlying harm, built from OpenAI's published prevalence data, is in the millions of conversations. The units differ, conversations against incidents, so this is not a capture rate. It does show how small the databases' counts are relative to plausible harm. The appendix documents why: AIID depends on 123 named and some anonymous contributors who mostly submit articles they happen to read. AIM's automated pipeline splits events across its four-day window and admits trend stories.

## Key numbers
- AIID 1,460 incidents; AIM 9,218 incidents and 5,312 hazards, "at the time of writing" (App. A.2; ^f3).
- AIID: 5,866 submissions, 4,932 from 123 named contributors, 934 anonymous (App. A.2; ^f4).
- Case study 2025: AIID 12 full matches; AIM 77, falling to 3 cases after de-duplication (§3.1; ^f6).
- Point estimate of harmful conversations: about 2.4 million (2024) and 4 million (2025) (§3.1; ^f8).
- 42 practitioner interviews; 44 survey respondents (§3.3).

## Methods and limits
- The database comparison is a single case study of one harm type, filtered with an LLM assessor whose agreement with humans was checked on very few points (§3.2: "negligible statistical significance").
- No overlap percentage between AIID and AIM is computed. "Substantially overlapping" is a qualitative judgment.
- The point estimate relies on generalising OpenAI's figures to other platforms. The authors rate it medium confidence.
- The paper is not about developer- or evaluator-disclosed agent incidents, and does not test databases against such disclosures.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2604.21412\"". Frontmatter now uses that verified record and its retraction check. Previous title: "A Pragmatic Classification Framework for AI Incident Monitoring". Previous issued: 2026-07-02. Previous publisher: "arXiv (Second Workshop on Technical AI Governance Research, TAIGR @ ICML 2026)". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
