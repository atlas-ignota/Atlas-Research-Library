---
type: source
kind: paper
title: "From Incidents to Insights: Patterns of Responsibility following AI Harms"
author: ["Richards, Isabel", "Benn, Claire", "Zilka, Miri"]
issued: 2025-11-04
publisher: "Proceedings of the 5th ACM Conference on Equity and Access in Algorithms, Mechanisms, and Optimization (EAAMO '25)"
link: "http://dx.doi.org/10.1145/3757887.3763018"
doi: "10.1145/3757887.3763018"
arxiv: "2505.04291"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# From Incidents to Insights: Patterns of Responsibility following AI Harms (Richards et al 2025)

**Provenance.** Published at ACM EAAMO 2025 (DOI above). The version read in this session is the arXiv preprint 2505.04291v1 (7 May 2025), retrieved with `fetch-source`. Sections 1–4.2 were read. Section numbers refer to the preprint; the published version was not compared. A delegated reader found it while searching for AIID audits.

**Who is behind it.** Researchers at Cambridge's Leverhulme Centre for the Future of Intelligence and Department of Engineering. They are academic analysts independent of the AIID. The paper accepts that the AIID "falls short in its original mission" and looks for other uses of it (Abstract).

## Facts
- Dataset: "The dataset, as downloaded on the 10th of March 2025, contains 962 incidents and 4743 related reports, submitted since 2019" (§3.1). ^f1
- Developer disclosure is rare: "since the 'response' initiative began, only 5.8% of new incidents have responses, and there are no incidents with expert speculative labelling" (§2.1.1). ^f2
- Of reports, "3.4% of the submitted reports have been tagged as responses. This corresponds to 163 reports, unevenly distributed among 48 incidents" (§4.2). ^f3
- Most "responses" are not developer responses: "a qualitative analysis of the reports confirmed that 97% of the tagged responses do not meet the definition of a response" (§4.2). The few that did meet it (5 of 163) "lacked the substantive technical detail required for effective learning" (§5). ^f4
- Representativeness: "The incidents captured in the AIID are not a full, nor a representative set of the type and frequency of AI-related harms worldwide. One main reason for this sampling bias is the reliance on media reporting" (§3.2.4). ^f5
- Selection beyond media: "only a very small fraction of the incidents reported in the media will be submitted to the database, and these are almost exclusively from media reports in English" (§3.2.4). This is asserted, not measured. ^f6
- Counts track reporting: "accumulated data typically reflects reporting behaviour more than occurrence [Macrae, 2016]" (§3.2.4). ^f7
- In 9.4% of incidents neither developer nor deployer is known (§4.1.2). ^f8

## Views
- The authors argue the AIID "may not effectively facilitate direct technical learning for developers and deployers". It is better used for "documenting how different actors respond when things go wrong" (§1). ^v1
- They find "having identifiable responsible parties does not correlate with better accountability". Incidents involving major technology companies "generated non-to-few formal responses" (§1). This is a pattern within a biased sample, flagged as not representative. ^v2

## Summary
Richards, Benn and Zilka analysed the whole AIID as of March 2025: 962 incidents and 4,743 reports. They studied the incidents tagged with "responses" in detail. Their starting point is that the database, modelled on aviation, was meant to support technical learning from failures, but its media-sourced reports lack implementation detail. The AIID tried to fix this by inviting developers and deployers to submit responses. That initiative has largely failed: only 5.8% of new incidents carry a response tag, and 97% of tagged "responses" turn out to be reactions from other actors or indirect acknowledgements. Only 5 of 163 met the definition, and those lacked technical depth. The authors therefore treat the AIID as a record of societal reaction rather than of technical failure. They note the sample is shaped by media coverage, by which media stories editors happen to submit, and by English-language sources.

This is direct evidence that a public AI incident database populated from news receives almost nothing from the developers responsible. That contrasts with the 2026 agent incidents in the [[AI agent incident record]], which come mainly from labs' own reports.

## Key numbers
- 962 incidents, 4,743 reports, as of 10 March 2025 (§3.1; ^f1).
- 5.8% of new incidents have response tags (§2.1.1; ^f2).
- 163 reports (3.4%) tagged as responses across 48 incidents; 97% not true responses; 5 of 163 qualified (§4.2, §5; ^f3, ^f4).
- 9.4% of incidents with unknown developer and deployer (§4.1.2; ^f8).

## Methods and limits
- Mixed methods on one database. The coding of "true responses" is the authors' own.
- The media-coverage and English-only claims are not quantified.
- The data end March 2025, before the 2026 lab-disclosed agent incidents.
