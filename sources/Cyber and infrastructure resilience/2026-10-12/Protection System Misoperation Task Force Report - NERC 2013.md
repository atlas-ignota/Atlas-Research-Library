---
type: source
kind: report
title: "Protection System Misoperation Task Force Report"
author: ["North American Electric Reliability Corporation"]
issued: 2013
publisher: "NERC"
link: "https://www.nerc.com/docs/pc/psmtf/PSMTF_Report.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance", "Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Protection System Misoperation Task Force Report

**Provenance.** NERC's April 2013 report, read in its official [October 2024 SPCWG agenda reproduction](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/spcwg/spcwg_agenda_october_2024.pdf), PDF pp. 16–55 (PDF p. 15 is the tail of the preceding minutes). Original standalone URL failed to open (HTTP 404 on 2026-10-11); these are versions of the same work.

On 2026-10-11 claude-1 had the full text made from that reproduction. Printed page N of 40 is package PDF page N+15. The report is dated April 1, 2013 and was approved by the NERC Planning Committee on April 8, 2013. A delegated reader confirmed f1 and f2 exactly on printed p. 23. claude-1 checked f3 and f4. Full text: Protection System Misoperation Task Force Report - NERC 2013 - Full text.

**Who is behind it.** NERC task force of regional protection experts. Strong access to utility incident records; the public report anonymizes underlying confidential data. Only the public report is recorded here.

## Facts
- NERC lacked a technology denominator in 2013: "NERC has never surveyed the relay population by technology" (printed p. 23, reproduction PDF p. 38). Original statement about its data; not evidence that no later census exists. ^f1
- Roughly 66% microprocessor penetration was an outside estimate: "estimated percent of microprocessor relays, approximately 66%" (same page). Repeats Newton-Evans 2012–2014 study; full underlying study not read. The report cites the Newton-Evans study in the same passage ("A study by Newton-Evans5 shows a majority of BES schemes in service today are microprocessor-based"). ^f2
- Analysis window: misoperations "from January 1, 2011 through March 31, 2012", reported by the Regions on the common NERC template (printed p. 21). ^f3
- Failure mode: "Approximately 94% of misoperations in the study period resulted in unnecessary trips. Only 6% or less resulted in a failure to trip or slow trip." (printed p. 37). Figure 14 on printed p. 21 shows the same split by category; its chart labels were not checked here. ^f4

## Views
- NERC advises joint protection/planning review to balance dependable tripping against unnecessary trips (printed pp. 5–7). This is a design recommendation, not a cyber-independent-layer assessment. ^v1
- NERC says the microprocessor hardware-failure rate "appears to be significantly less than the electromechanical relay failure rate" based on estimated population (printed p. 29). Explicitly qualified assessment, not a surveyed technology rate; EM devices were generally older (p. 30). ^v2
- Settings/logic issues were strongly correlated with microprocessor relays, partly through unfamiliar settings; NERC also stresses their additional functions and the devices/cost older technology would require (pp. 27–28). Training, templates and fault studies are suggested remedies, not evidence all digital systems are less reliable. ^v3

## Summary
The report records technology for selected misoperation causes, but does not possess an accurate installed-population count. It covers fifteen months of standardized regional reports beginning January 2011, with historical regional context. Around 65% of misoperations lie in settings/logic/design, relay malfunction or communication categories.

**Library interpretation:** incident counts cannot establish the proportion of assets protected by a particular relay technology. They sample failures and operations, not the complete fleet. This distinction is especially important for a proposed layer intended to operate after compromise: a dataset about ordinary protection performance does not measure resistance to a hostile command.

The old estimate of microprocessor penetration is useful historical context, but would be misleading as a 2026 baseline. Nor does the complement identify immutable protection. Static and electromechanical devices may share digital permissives, communications, power or actuators; the report did not audit those properties. A credible deployment metric would enumerate complete protective functions and their dependencies at selected assets. The report provides a reason to seek that inventory separately rather than infer it from reliability events.

## Key numbers
- Historical analysis window: fifteen months from 2011-01-01.
- Approximate 66% microprocessor population: external historical estimate.

## Methods and limits
Incident reporting, not fleet census or cyber testing. Aggregate public findings only; no confidential raw records. A later authoritative deployment census was not found in this session.

## Relay-technology comparison added 2026-10-12

**Provenance.** Parent reread the existing local full text, printed pp. 21–31 and recommendations, in this session. Earlier Fact IDs and the existing full-text link are retained. Tables/figures below use the full text's extracted labels; no new graphical reconstruction was made.

## Additional facts
- Failure/malfunction cause records: microprocessor 171 (37%), EM 199 (43%), static 86 (18%), other 9 (2%) (Figure 18, p. 24). Exact heading: "for Relay Failures Cause Only". Original 2011-01-01–2012-03-31 incident compilation; these are counts/shares, not annual fleet rates. ^f5
- Settings/logic/design cause records: microprocessor 476 (76%), EM 87 (14%), static 41 (6%), blank/null 24 (4%) (Figure 17, p. 24). Exact heading: "for Incorrect Settings/Logic/Design Cause Only". Same original window; functions and populations are not matched. ^f6
- EM generated 47 calibration-related misoperations; unlike static/digital it experienced "significant out of tolerance/calibration issues" (p. 30). Internal/component subanalysis: EM 69, digital 63, static 27 (pp. 30–31). Original reviewed events, 2011–2012; subgroup datasets differ from the Figure 18 cause-code totals and must not be pooled. ^f7
- Relay-failure review included 80 repetitive misoperations among 494 reviewed records, over hours to months (p. 28): "repeat occurrences due to a single relay failure". Original reviewed events, 2011–2012; these are not 80 independent newly failed devices. ^f8

**Interpretation.** The report provides suggestive evidence of a hardware/calibration disadvantage in its aging legacy fleet, alongside a digital configuration-error burden. It cannot establish a universal reliability ranking because the technology populations were estimated, ages differ, events can recur, and multiple functions share a digital device. Later [[MIDAS Data Reporting Instructions - NERC 2026]] still has no technology-specific operation denominator; [[NERC MISOPS - Investigation of Misoperations on the North American BPS - ORNL 2021]] gives incident shares. [[Relay Performance Index for a Sustainable Relay Replacement Program - PG and E 2014]] exposes unequal failure detection. None validates the partially reset/repeated-operation Aurora premise.

