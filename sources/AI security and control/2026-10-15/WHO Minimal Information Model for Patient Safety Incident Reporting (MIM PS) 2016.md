---
type: source
kind: standard
title: "Minimal Information Model for Patient Safety Incident Reporting and Learning Systems: User Guide"
author: ["World Health Organization"]
issued: 2016
publisher: "World Health Organization"
link: "https://iris.who.int/bitstream/handle/10665/255642/WHO-HIS-SDS-2016.22-eng.pdf"
report-number: "WHO/HIS/SDS/2016.22"
accessed: 2026-10-15
license: "© World Health Organization 2016. All rights reserved (permission requests via WHO Press)"
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# WHO Minimal Information Model for Patient Safety Incident Reporting (MIM PS), 2016

**Provenance.** A 12-page WHO user guide, WHO/HIS/SDS/2016.22. A delegated reader retrieved it through a Wayback capture of the IRIS PDF, since the direct IRIS link timed out. This lane read the extracted text (pp. 1–9) in this session. It is printed "© World Health Organization 2016 All rights reserved", with requests to reproduce routed through WHO Press. No full text is made, since reuse permission is not established.

**Who is behind it.** WHO's patient-safety programme, in a joint EU–WHO project "supported financially by the European Commission (Directorate-General for Health and Food Safety – DG-SANTE) in 2014-15" (p. 2). It is a normative guidance document from the body that also authored the more complex International Classification for Patient Safety (ICPS).

## Facts
- Purpose: "a list of information categories that should be collected as a minimum, when reporting an adverse event" (p. 2). ^f1
- Validation basis: validated "in ten European countries … more than four hundred anonymous data sets were collected from diverse existing reporting systems" (p. 2). The result is stated only as "A high rate of compliance of the different reports/reporting systems studied with MIM PS … content" (p. 9), with no numbers. ^f2
- The eight elements are patient information (age, sex), incident time, incident location, agent(s) involved (with optional flags for suspected cause, contributing factor and mitigating factor), incident type, incident outcome(s), resulting action(s) and reporter's role (Figure 1, p. 8). ^f3
- Cause is deliberately excluded at intake: "Any agent involved as the cause of the incident should only be indicated after a root cause analysis has been performed and should not be presented at the reporting stage" (p. 5). "Causative attributes were omitted from the minimal information model based on the consideration that 'Causes' can only be completed after elicitation of concomitant factors in the incident" (p. 7). ^f4
- Agents are recorded without implying cause: the rationale is "To identify the agents used before, during or after the incident without inferring any causal relation with the incident" (p. 5). ^f5
- Free text is kept on purpose: "Nuances and sensitivities that characterize adverse event reports can be best expressed in free text rather than in check boxes or preselected lists. While free text is not immediately usable for statistical purposes, and is prone to subjective interpretation and valuation, it can nevertheless facilitate the learning component" (p. 7). The validated model "should have a structured part … and a free text part" (p. 9). ^f6
- WHO cites "the complex applicability of the International Classification for Patient Safety" as part of the case for "a common simplified approach" (p. 9). ^f7

## Views
- WHO presents the MIM PS as a "ground zero tool" and "a minimum set of data to be collected to meaningfully inform the learning process", to be expanded in tiers "as necessary and affordable" (pp. 3, 9). Confidence rests on the mapping exercise, not on measured fill rates. ^v1

## Summary
After its 2009 ICPS proved hard to apply, WHO cut patient-safety reporting to eight elements that a frontline reporter can fill at the time. The reporter records who or what was involved (agents) without asserting cause. Cause is deferred to root-cause analysis, with optional flags for suspected cause, contributing factor and mitigating factor. A free-text narrative is kept alongside the structured part. The design rests on the view that intake reporters cannot know causes. It was validated by mapping over 400 data sets from existing systems in ten European countries, but the guide reports no fill rates or burden measures.

For AI agent incidents, this separates what an operator can report early (the systems, tools and parties involved; time; place; outcome; actions taken; reporter role) from what only investigation can establish (cause). The EU GPAI template asks for root cause at the reporting stage; Sidhu et al.'s proposal defers it.

## Key numbers
- 8 elements in the basic model, 10 in the advanced one (contents, p. 1; Figure 1, p. 8).
- More than 400 data sets from 10 European countries, 2014–15 (^f2).

## Methods and limits
- Validation is by mapping to existing systems, not a reporter study. "High rate of compliance" is unquantified.
- It is a guide, with no field-completeness data, and the ICPS critique is a single sentence.
