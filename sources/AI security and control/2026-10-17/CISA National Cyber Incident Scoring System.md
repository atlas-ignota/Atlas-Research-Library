---
type: "source"
kind: "report"
author: ["Cybersecurity and Infrastructure Security Agency"]
publisher: "Cybersecurity and Infrastructure Security Agency"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Incident severity scoring and crisis escalation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "CISA National Cyber Incident Scoring System (NCISS)"
link: "https://www.cisa.gov/topics/cyber-threats-and-response/incident-response/cisa-national-cyber-incident-scoring-system-nciss"
---

# CISA National Cyber Incident Scoring System

**Provenance.** CISA’s defining webpage and its six-page linked PDF, found via the PPD-41 schema. Both original texts read. Neither retrieved edition displays a publication date, so issued is omitted. PDF: https://www.cisa.gov/sites/default/files/publications/CISA_National_Cyber_Incident_Scoring_System_S508C.pdf .

**Who is behind it.** CISA’s national incident-response function describing its own prioritization method. Authoritative for intended internal use; claims of greater objectivity/timeliness are institutional assessments without a comparative validation study here.

## Facts

- NCISS normalizes a "weighted arithmetic mean" to a score from 0 to 100 (webpage Formula; PDF pp.1–2). Eight inputs are functional impact, observed activity, location of that activity, actor characterization, information impact, recoverability, cross-sector dependency and potential impact. Weights/values depend on the organization’s assessment process. Original published method; accessed 17 October 2026. ^f1
- Assignment "drives CISA urgency, pre-approved incident response offerings, reporting requirements, and recommendations for leadership escalation" (Priority Levels; PDF p.2). The public text states these effects but does not disclose each level’s complete offerings, staffing or notification rules. Same retrieved edition; original design. ^f2

| Priority | Published criterion, paraphrased from Priority Levels (PDF pp.2–3; webpage) |
| --- | --- |
| Emergency / black | Imminent threat to broad critical-infrastructure services, government stability or US lives; source anchor "imminent threat". |
| Severe / red | Likely significant effects on health/safety, security, economy, relations or liberties; "significant impact". |
| High / orange | Likely demonstrable effects on those interests or public confidence; "demonstrable impact". |
| Medium / yellow | Possible effects on those interests; "may affect". |
| Low / green | Effects on those interests unlikely; "unlikely to affect". |
| Baseline–Minor / blue | Highly unlikely effects, but potential merits "additional scrutiny". |
| Baseline–Negligible / white | Highly unlikely effects. Current webpage stops there; PDF mistakenly repeats Minor’s extra scrutiny sentence. "highly unlikely" is common to both editions. |

^f3

All rows are original CISA priority definitions in the undated retrieved edition. CISS has six levels including one Baseline; NCISS divides that bottom group, producing seven displayed priority labels.

- For connected incidents, campaign priority starts at the highest component priority. If "three or more component incidents" share that maximum, campaign priority rises one level (Multiple Connected Incidents; PDF p.3). This is a specified aggregation rule, distinct from the Overview’s broader admission that correlated risks may need expert human escalation. Same edition; original method. ^f10
- National potential impact means a similar event at two entities can receive "significantly different scores" (Overview; PDF p.1). Location is to be updated as evidence changes (PDF p.4), and potential impact is a best-guess estimate rather than a comprehensive entity-importance measure (PDF p.6). Same edition; original caveats. ^f11

## Views

- CISA argues that discrete verifiable inputs reduce individual analyst bias while acknowledging unavoidable perspective differences (Overview). It claims improved prioritization/timeliness in Conclusion; no measured inter-rater reliability, before/after response time or rerating frequency is supplied. ^v1

## Summary

NCISS converts technical observations, recovery requirements and entity importance into national triage priorities. It deliberately differs from a stand-alone organization’s impact rating: dependence on a nationally important service changes the priority even if the local technical incident is similar.

The output guides urgency, available response support and leadership escalation. The public methodology does not expose a binding response package for every band. Expert judgment remains important for correlated incidents and uncertain national impact. A specific three-at-the-maximum rule handles one form of campaign aggregation, while the document still warns that the numerical model cannot capture all correlated risks.

## Key numbers

- Eight scoring categories; normalized 0–100 score.
- Six broad aligned priorities, with Baseline split into two.
- Three or more components at a campaign’s highest priority raise it one level.
- Numeric band cutoffs are not given in this document; the dated FY2022 operational table is preserved separately in [[CISA Threat Hunting - FY2023 report and NCISS distribution]].

## Methods and limits

Normative method with analytical and discrete inputs; no validation dataset. Preserve the webpage/PDF discrepancy at Baseline–Negligible. The location-of-activity levels 0–7 describe network placement and must not be confused with the overall severity ladder.
