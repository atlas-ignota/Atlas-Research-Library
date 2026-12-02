---
type: source
kind: report
title: "Electronic Support for Public Health–Vaccine Adverse Event Reporting System (ESP:VAERS)"
author: ["Lazarus, Ross", "Klompas, Michael", "Harvard Pilgrim Health Care"]
issued: 2011
publisher: "Agency for Healthcare Research and Quality"
link: "https://digital.ahrq.gov/sites/default/files/docs/publication/r18hs017045-lazarus-final-report-2011.pdf"
report-number: "Grant R18 HS 017045, final report"
accessed: 2026-10-14
tier: 3
areas: ["AI security and control"]
topics: ["Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ESP:VAERS final grant report (Lazarus et al., AHRQ)

**Provenance.** The final report of an AHRQ-funded grant to Harvard Pilgrim Health Care, covering 1 December 2007 to 30 September 2010. The file name dates it to 2011. A delegated reader found it, and it was retrieved with `fetch-source` and read in part this session. It is the usual source of the claim that "fewer than 1% of vaccine adverse events are reported".

**Who is behind it.** PI Ross Lazarus with Michael Klompas, both at Harvard Pilgrim Health Care, funded by AHRQ. The authors were building an automated detection tool, so they have an interest in showing passive reporting is weak.

## Facts
- The widely quoted sentence is an uncited background statement, not a measurement: "Although 25% of ambulatory patients experience an adverse drug event, less than 0.3% of all adverse drug events and 1-13% of serious events are reported to the Food and Drug Administration (FDA). Likewise, fewer than 1% of vaccine adverse events are reported" (Results, p. 6). The sentence carries no citation. ^f1
- The planned comparison with VAERS never ran: "due to restructuring at CDC and consequent delays in terms of decision making, it became impossible to move forward with discussions regarding the evaluation of ESP:VAERS performance in a randomized trial, and compare ESP:VAERS performance to existing VAERS and Vaccine Safety Datalink data. Therefore, the components under this particular Aim were not achieved" (Methods, Aim 3, p. 5). ^f2
- The automated flagging of electronic health records found many candidate events. Of 1.4 million doses given June 2006 to October 2009, "35,570 possible reactions (2.6 percent of vaccinations) were identified" (Results, p. 6). These were preliminary data, and the report says "there was never an opportunity to perform system performance assessments" (p. 6). ^f3

## Views
- The report presents automated EHR-based detection as a way past low passive-reporting rates. It does not evaluate that claim against VAERS (^f2). ^v1
