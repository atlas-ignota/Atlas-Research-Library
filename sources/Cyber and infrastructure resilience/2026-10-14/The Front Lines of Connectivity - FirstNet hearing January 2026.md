---
type: source
kind: testimony
title: "The Front Lines of Connectivity: Examining FirstNet's Role in Public Safety"
author: ["United States Senate Committee on Commerce, Science, and Transportation","Agnew, Scott","Davis, Cory"]
issued: 2026-01-28
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/CHRG-119shrg64226/pdf/CHRG-119shrg64226.pdf"
report-number: "S. Hrg. 119-484"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Front Lines of Connectivity: Examining FirstNet's Role in Public Safety

**Provenance.** Official record of January 28, 2026 hearing, printed in 2026. Read the cover, witness identifications and Salt Typhoon questions for the record at printed pp. 59–60 and 71 (physical PDF pp. 63–64 and 75). Written answers are not separately dated; do not assume every answer was spoken on hearing day.

**Who is behind it.** AT&T's Scott Agnew and Verizon's Cory Davis answer Senator Maria Cantwell about public-safety network security. Both represent affected carriers with commercial/reputational interests and competing public-safety products. Publication by Congress authenticates the testimony, not the technical truth of every carrier claim. Mandiant's underlying reports are not reproduced.

## Facts

- AT&T says "Mandiant verified that AT&T had contained the cyber incident" in March 2025 (p. 60, Agnew answer to Q3). As reported in this 2026 record; original operator statement repeating its assessor, not a directly reviewed Mandiant finding. ^f1
- AT&T reports it has not identified Salt Typhoon activity "since October 7, 2024" (same answer). Original operator non-detection claim through its undated written response; it does not publish a detection probability, scope or proof of every access path removed. ^f2
- Verizon reports no evidence of actor presence "since October 9, 2024" and no federal agency alert of activity after that time (p. 71, Davis answer to Q3). Same evidential status; original carrier report, not a national clean-network certification. ^f3
- Verizon says Frontline "rides on top of Verizon’s commercial wireless network infrastructure" and acknowledges penetration potentially affected both, but reports no indication Frontline or its subscribers were specific targets (p. 71, Q1–Q2). Original operator architectural/incident claim; untargeted is not the same as technically inaccessible. ^f4
- Asked specifically if FirstNet was penetrated, AT&T answers that "All major U.S. telecommunications carriers, including AT&T, were victims" (p. 60, Q1). The answer does not plainly resolve FirstNet-specific penetration and should not be treated as a comprehensive government victim census. ^f5
- Cantwell's questions state that the requested third-party assessments were not supplied by either company (pp. 60, 71). Quote: "also didn’t receive anything" (p. 60). Original congressional oversight account, without the underlying correspondence here. ^f6

## Views

- AT&T advocates continuing network hardening and multilayered defense (p. 60, Q4). Its answer to the specific yes/no question about unremediated vulnerabilities is general rather than an itemized remediation attestation. No quantified confidence is offered. ^v1

## Summary

The questions for the record provide direct, relatively recent operator accounts of Salt Typhoon containment. AT&T dates the last activity it identified to October 7, 2024, and says Mandiant verified containment in March 2025. Verizon dates its last evidence of presence to October 9, 2024, and says federal agencies have not subsequently notified it of activity.

These are narrower claims than proof that all intruders were evicted from every U.S. telecom network. Neither the assessor's evidence nor a detection-performance estimate is published. The word containment should be preserved rather than automatically translated into complete and lasting eradication. The exact submission dates of the written answers are not supplied.

Public-safety networks are not cleanly resolved. Verizon explains that Frontline shares its commercial infrastructure and potentially shared the exposure, while finding no targeted Frontline subscribers among the particular high-level numbers investigated. AT&T's answer to whether FirstNet was penetrated instead acknowledges carrier victimhood generally. Its answers about remaining weaknesses describe process, without directly listing unremediated findings.

This hearing is therefore valuable both for carrier-specific assurance and its auditability limits. Cantwell reports unsuccessful requests for underlying assessments. Her subsequent February 3 letter gives a fuller account of that dispute; it is a separate work and an oversight allegation, not independent proof of continuing intruder presence.

## Key numbers

- AT&T last identified activity: October 7, 2024; claimed Mandiant containment verification: March 2025 (p. 60; f1–f2).
- Verizon last evidence of presence: October 9, 2024 (p. 71; f3).
- No nationwide operator count, clearance fraction or recurrence rate.

## Methods and limits

Read the cited cyber-security exchanges, not the full hearing's operational/contract disputes. Carrier testimony and an inaccessible assessor are not two independent confirmations. Distinguish containment, non-detection, remediation of every weakness and prevention of future entry.
