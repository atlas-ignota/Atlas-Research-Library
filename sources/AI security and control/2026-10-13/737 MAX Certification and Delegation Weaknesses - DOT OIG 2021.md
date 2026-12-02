---
type: source
kind: report
title: "Weaknesses in FAA’s Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8"
author: ["U.S. Department of Transportation, Office of Inspector General"]
issued: 2021-02-23
publisher: "U.S. Department of Transportation, Office of Inspector General"
link: "https://www1.oig.dot.gov/library-item/38302"
report-number: "AV2021020"
accessed: 2026-10-13
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety","Resident regulators and independence of embedded oversight"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 737 MAX Certification and Delegation Weaknesses - DOT OIG 2021

**Provenance.** Official audit summary and live recommendation-status table; full audit not read.

**Who is behind it.** Departmental inspector general reviewing FAA, requested by Transportation Secretary and Congress.

## Facts

- FAA/Boeing "followed the established certification process" while FAA lacked complete understanding of MCAS assessments before the first accident (What We Found). As of 2021 audit; original audit finding. ^f1
- Recommendation 3 requires "failure probability analysis and key assumptions" (recommendation table). As of October 2026 page; original recommendation, marked closed December 19, 2024. ^f2

## Views

- OIG finds delegation arrangements inadequate to ensure assessor independence and sufficiently informed oversight (What We Found); an institutional failure despite process compliance. ^v1

## Summary

Regulated certification can still lose essential information about assumptions and design changes. The audit identifies deficiencies and corrective recommendations; the present table records subsequent implementation closures.

## Key numbers

- Recommendation 3 closed 2024-12-19; recommendation 5 closed 2025-12-11 (live table).

## Methods and limits

Summary-only reading; recommendation closure is not demonstrated effectiveness. Historical findings should not be described as all unchanged.

## 2026-10-16 — codex-1 — gpt-6 — Change screens

**Provenance.** Added focused reading of the actual 23 February 2021 audit PDF, printed pp.10–20 and 26–29, from its official attachment; the earlier note had read only the summary. 737 MAX Certification and Delegation Weaknesses - DOT OIG 2021 - Full text

**Who is behind it.** Independent departmental performance audit, April 2019–December 2020, using FAA/Boeing records, site visits and interviews (Exhibit A). Boeing limited interviews of its personnel because of liability concerns; the two ODA staff interviewed about undue pressure were not asked about specific MAX certification decisions (p.44). OIG reconstructs the certification process, rather than conducting a complete accident-cause investigation.

### Facts

- Boeing's early 2016 Revision D extended MCAS to slower flight and “increased the maximum range of MCAS from 0.55 degrees to 2.5 degrees” (p.16, prose; footnotes 38–40). As reconstructed 2021; original audit of company/agency evidence. Footnote 38 gives activation 0.2–0.84 Mach versus previously above 0.67 Mach. These are stabilizer movement/activation parameters, not accident rates. Revision E was the installation version at amended-type-certificate issuance (p.17 n 42). ^f20261016c1-1
- The audit reports that Boeing did not directly tell certification engineers of the increased range; internal revision documents “were not required certification deliverables” (p.17). As reconstructed 2021; original audit finding. Some crew-response assumptions should have appeared in the safety assessments supplied to FAA, according to FAA (same page). ^f20261016c1-2
- Knowledge was uneven across FAA: “Boeing briefed FAA flight test personnel in May 2016” about the increased range, but did not directly inform certification engineers (p.20). As reconstructed 2021; original audit. Some certification personnel attended later foreign-regulator briefings, which FAA did not treat as appropriate submission of certification material. ^f20261016c1-3
- Repeated activations were not tested: “it did not test repeated MCAS activations” (p.16). As reconstructed 2021; original audit of Boeing tests/assumptions. Boeing assumed repeated activation was no worse than a single activation but omitted that conclusion from deliverables (pp.16–17). ^f20261016c1-4
- Boeing initially did not assess flight-system revisions including MCAS as significant (p.11: “as significant in its initial application”). As reconstructed 2021; original audit. This concerns the Changed Product Rule (§§21.19/21.101); this report does not establish that Revision D was formally misclassified as a minor type-design change under §21.93. ^f20261016c1-5
- Actual oversight was late: “nearly 90 percent of documented oversight was performed after the aircraft received certification in March 2017” (p.28). As assessed 2021; OIG analysis of MAX supervision records. The contemporaneous requirement was one ODA oversight activity annually per FAA certification-team engineer, not one per project (p.28). The percentage is a prose finding; flattened Table 2 values were not reused. ^f20261016c1-6

### Views

- OIG concluded incomplete guidance and fragmented communication left engineers without sufficient understanding of the changed function (pp.16–20). Its account is evidence of a failed information/review boundary during certification, not a demonstration of unapproved post-deployment MCAS modification or a specific §21.93 enforcement finding. ^v20261016c1-1

### Summary

MCAS changed materially during initial certification, while important documents and assumptions remained internal or arrived late. OIG records both a technical expansion—more stabilizer movement at slower speeds—and the institutional path by which flight-test personnel knew details that certification engineers did not fully understand. Boeing's internal revision document was not a required deliverable. Other important assumptions should have appeared in required assessments, but the gap was not repaired by informal awareness in other FAA offices.

The audit therefore supports a more precise historical record than saying that FAA simply never reviewed MCAS or that Boeing alone changed a deployed aircraft. MAX received an amended type certificate; the missed review concerned the evolving function, failure combinations and supporting assumptions within that process. The separate classification of a system as non-significant affected scrutiny under the Changed Product Rule. A formal finding that Revision D violated the major/minor rule was not identified here. Most recorded ODA oversight on MAX came after certification, showing why the existence of an audit obligation does not establish timely pre-certification scrutiny.
