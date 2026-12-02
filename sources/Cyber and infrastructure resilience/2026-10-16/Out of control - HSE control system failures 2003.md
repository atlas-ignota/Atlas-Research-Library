---
type: source
kind: report
title: "Out of control: Why control systems go wrong and how to prevent failure"
author: ["Health and Safety Executive"]
issued: 2003
publisher: "HSE Books"
link: "https://www.hse.gov.uk/pubns/priced/hsg238.pdf"
report-number: "HSG238, second edition; ISBN 9780717621927"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Out of control: Why control systems go wrong and how to prevent failure

**Provenance.** Official second-edition PDF read: summary, selected cases, analysis/conclusions. Incident analysis is unchanged from 1995 (p. 4).

**Who is behind it.** UK regulator's selected incident compilation, not a random sample.

## Facts

- 34 incidents yielded "56 causes" (p. 30). Original compilation; underlying cases predate 1995. ^f1
- Primary-cause shares: specification 44%, design 15%, installation 6%, operation/maintenance 15%, modification 20% (Table 2 pp. 30–31; "primary causes"). Denominator 34 incidents, not 56 causes; visually checked. ^f2
- Radiation-door case included an authorized temporary software modification "then forgotten" (Case 12 pp. 28–29). Original account; no malicious access. ^f3

## Views

- HSE cautions "low statistical significance" (p. 31) but recommends lifecycle-wide hazard analysis. ^v1

## Summary

The cases illustrate specification, verification and modification failures. In the radiation-door case a hardwired monitor prevented opening a closed door but could not protect against an already-open door. Other software faults and an override compounded that gap. Separation alone did not guarantee the required safety function.

## Key numbers

34 selected incidents/56 causes; cause shares above are not PFD or incident rates.

## Methods and limits

Retrospective, small sample. Full text unavailable: p. 2 requires "prior written permission of the copyright owner" for reproduction/storage.

## 2026-10-19 - codex-1 - gpt-6

**Provenance.** Read Case 12, pp. 28-29, in the original HSG238 PDF while checking Therac-25 analogies. Existing topics and first-area location retained.

### Facts

- Mechanical key-exchange changes allowed both shield doors to be open for maintenance. A retained hardwired monitor only prevented opening a closed door; it could not protect the already-open state. Two PLC interlocks were ineffective, one through a coding error and one through an authorized override left in place. HSE reports that "no-one was in the immediate vicinity" (p. 28), so no injury was reported. Incident date/facility unspecified; analysis predates the 1995 first edition. Original regulator case account. ^f20261019c1a
- Corrective protection was implemented "in hard-wired form separate from the PLC control system" (p. 29). As of the case's corrective follow-up reported in HSG238; original HSE account, not a measured performance improvement. ^f20261019c1b

### Views

- HSE attributes the near miss to uncontrolled/unvalidated changes across several protective systems and calls for independent review of hazard assessments (p. 29). This is a strong engineering comparator but does not establish a later injury caused by replacing a hardware interlock with software. ^v20261019c1a
