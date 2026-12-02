---
type: "source"
kind: "report"
title: "A Special Inquiry Regarding the Accuracy of FBI Statements Concerning its Capabilities to Exploit an iPhone Seized During the San Bernardino Terror Attack Investigation"
author: ["United States Department of Justice Office of the Inspector General"]
issued: "2018-03-27"
publisher: "DOJ Office of the Inspector General, Oversight and Review Division"
link: "https://www.oversight.gov/sites/default/files/documents/reports/2018-03/o1803.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Compulsory evidence for incident investigations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
report-number: "18-03"
---

# A Special Inquiry Regarding the Accuracy of FBI Statements Concerning its Capabilities to Exploit an iPhone Seized During the San Bernardino Terror Attack Investigation
**Provenance.** Official report 18-03, dated March 2018; the Oversight.gov publication record supplies March 27. The former OIG URL returned 404, so the report was retrieved through the inspector-general repository. Chronology, findings and conclusion read; the converted full text contains all 17 physical pages.

**Who is behind it.** DOJ's statutorily established inspector general investigates FBI statements and internal coordination. It is institutionally within DOJ but independent of the litigating FBI units. Interviews and agency submissions underpin the account; the vendor is unnamed and its exploit is not disclosed. The report explicitly records disagreement over how vendor work was prioritized.

## Facts
- The FBI seized the phone December 3, 2015; obtained the Apple assistance order February 16; reported outside access March 28, 2016 (printed p.1). Quote: "successfully accessed the iPhone". As of March 28, 2016; original OIG inquiry, drawing on case filings and interviews. Seizure-to-access-report was 116 calendar days; order-to-report was 41, calculated from those dates. ^f1
- The relevant FBI unit began contacting vendors after a February 11 managers' meeting. One came forward March 16 and "successfully demonstrated the technique" March 20 (p.3). As of those dates; original interview-based chronology. The court was notified March 21; final success was reported a week later. ^f2
- OIG found no existing FBI access technique was knowingly withheld at the relevant testimony dates, but not all pertinent personnel had initially been consulted (pp.2–3,7,9–10). Quote: "not all relevant personnel had been engaged at the outset" (p.3). As of its March 2018 review; original investigative conclusion. ^f3

## Views
- OIG concludes earlier communication and coordination could have improved the search for options and the decision about whether/when to seek Apple's assistance (pp.9–10). The FBI disputed whether its vendor's development was delayed; OIG explains why the ROU chief's earlier awareness remained relevant regardless (p.10). Neither account provides a generic time-to-exploit estimate. ^v1

## Summary
The iPhone became readable through a third party, not compliance with the disputed Apple engineering demand. The interval is substantial relative to an urgent containment operation: 116 days from seizure to the report of successful access and 41 days from the assistance order. Those are case-specific elapsed times, not estimates of how long brute-force attacks generally take.

The inspector general examined whether officials had misrepresented the FBI's capabilities. It found that officials did not know of an available FBI solution at the relevant testimony dates, while criticizing a capability search that failed to involve all relevant personnel promptly. A unit with vendor relationships only began active outreach after a February meeting; by mid-March a vendor had a possible solution, and demonstration followed four days later. OIG and the FBI differed on whether prioritization by the unit accelerated the vendor's work.

This supports a practical distinction between possessing encrypted evidence, knowing an exploit exists, obtaining access, and securing a legal ruling. It also cautions against treating a provider's inability to decrypt as proof that no outside exploit can work. Conversely, success on a specific 2015-era phone cannot establish a repeatable access path into confidential CPUs or GPUs. The public report withholds the exploit and does not provide its technical scope, cost or portability.

## Key numbers
- December 3–March 28: 116 days; February 16–March 28: 41 days (p.1).
- March 16 possible solution; March 20 demonstration; March 21 notification (p.3). These are distinct milestones.

## Methods and limits
Retrospective interviews, documents and FBI draft-response comments; no disclosed exploit, controlled benchmark or confidential-computing test. The public report does not establish the evidentiary value of recovered material.
