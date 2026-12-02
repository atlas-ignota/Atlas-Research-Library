---
type: source
kind: report
title: "Energy Sector Security through a System for Intelligent, Learning Network Configuration Monitoring and Management (“Essence”)"
author: ["Miller, Craig", "Carnegie Mellon University", "Larmouth, Robert", "Pacific Northwest National Laboratory"]
issued: 2017-05-30
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "https://doi.org/10.2172/1360111"
doi: "10.2172/1360111"
report-number: "DE-OE0000684"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Energy Sector Security through a System for Intelligent, Learning Network Configuration Monitoring and Management (“Essence”)

**Provenance.** NRECA final DOE grant report, found by following Essence's utility-pilot history. Bib's title matches; it dates the record May 30, 2017, while the document's submission date is May 31. The [OSTI download](https://osti.gov/servlets/purl/1360111) is a DOCX despite the apparent report endpoint. Read its extracted body and tables; exact page mapping was not recovered, so locators below use task headings.

**Who is behind it.** National Rural Electric Cooperative Association grantee/developer account; Craig Miller is PI and Robert Larmouth project manager. CMU, PNNL, Honeywell, Cigital and utility/commercial partners contributed. The report discusses patent and commercialization interests. Bib's organization entries are preserved as supplied; they should not be read as the document's individual byline.

## Facts
- "Field testing was done at five electric utilities" (Accomplishments of Task 6). As of the grant ending December 2016; original project report. ^f1
- During those trials there were "few to no anomalies" (Task 6). As of field testing; original developer observation, with no exposure duration or attack denominator supplied. ^f2
- Simba could inject "errors in packet formation" as well as payload/value and timing errors (Task 5). As of the report; original description of laboratory test capability, not demonstrated attacker recall. ^f3

## Views
- NRECA says synthetic/replay Simba testing was more useful than field operation because low field data rates did not stress the system and anomalies were scarce (Task 6). This is the grantee's evaluation of its testing approach. ^v1

## Summary
Essence was intended to move from captured utility data through information, analysis, decisions and response. The report describes a two-cycle prototype programme, first tested at three North Carolina cooperatives in May–June 2015, and subsequently field tested at five utilities. Its deliverable was a prototype and commercialization plan rather than a mature commercial product.

The strongest evidence for this question is a limitation, stated plainly by the developer. Successful field installation did not provide enough anomalous events to evaluate detection usefully over the trial. The project instead built Simba, which can use abstractly generated values, real utility telemetry or power-flow model outputs, add variation and errors, and replay packet captures through a modeled network.

The report describes rapid time-accelerated testing as an intention; it does not report a measured attacker-detection delay. A stated acceleration objective therefore cannot be converted into operational time to detect. Nor does the report supply a table linking injected attack steps to alerts, false alarms or analyst adjudication. This is evidence of pilot execution and test-method development, with limited publicly quantified effectiveness.

## Key numbers
- Five utilities field tested (Task 6; f1).
- Three North Carolina cooperatives hosted the first prototype in May–June 2015 (Executive Summary); a different phase/population from the five-utility statement.

## Methods and limits
Developer/grantee final report. Synthetic errors are not a validated complete attack chain. No production false-alarm denominator, attack recall, detection-latency distribution or measured analyst effort. DOCX extraction lacks stable page markers; figures were not used to infer numerical performance.
