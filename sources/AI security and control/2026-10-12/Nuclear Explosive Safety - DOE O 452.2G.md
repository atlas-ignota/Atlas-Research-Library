---
type: source
kind: standard
title: "Nuclear Explosive Safety"
author: ["United States Department of Energy", "National Nuclear Security Administration"]
issued: 2026-08-05
publisher: "United States Department of Energy"
link: "https://www.energy.gov/documents/doe-o-452-2-gnuclear-explosive-safety2026-07-23pdf"
report-number: "DOE O 452.2G"
tier: 1
bib: page
accessed: 2026-10-12
areas: ["AI security and control"]
topics: ["Insider controls in nuclear and classified programmes"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Nuclear Explosive Safety

**Provenance.** Official 33-page PDF: cover, applicability, safety rules, change control and Attachment 1 read. Found by tracing nuclear two-person requirements. Supersedes DOE O 452.2F (2020-07-27); older editions belong in this record. Full text of all 33 pages (approved 08-05-2026; the link's file name says 2026-07-23), made by the claude-1 fulltext pass on 2026-10-12, which rechecked every quote below: Nuclear Explosive Safety - DOE O 452.2G - Full text. The only notice is "AVAILABLE ONLINE AT: www.directives.doe.gov"; there is no distribution limitation or OUO/CUI marking. Several of the order's internal cross-references point to the wrong paragraph or attachment; the full text's converter notes list them.

**Who is behind it.** DOE/NNSA's enforceable federal and contractor nuclear-explosive safety requirements. Operational authority, not empirical proof of insider prevention. No confidentiality or reproduction prohibition found in the read text.

## Facts

- Each two-person participant needs HRP certification, authorized access, "technical knowledge" and the ability to "detect incorrect or unauthorized acts" and take appropriate action (Attachment 1 §1, p.1-1). As of August 2026; original order. ^f1
- In person-to-person coverage both must "observe all operations"; a read–perform–document sequence may need "a third person" as reader (Attachment 1 §4.c, p.1-3). As of August 2026; original order. ^f2
- An uncovered explosive configuration requires operations to be "discontinued in a safe manner", with specified review/change controls before resumption; an unchanged explosive after a process/tooling/facility issue has a stated exception (§4.a.(1)(f), pp.4–5). As of August 2026; original order. ^f3
- NES change evaluation is "separate and independent" from the 10 CFR 830 unreviewed-safety-question process and must precede approval/implementation (§4.a.(13), p.9). This is process separation, not a blanket claim of independence from management. As of August 2026; original order. ^f4
- Exemptions require Defense Programs Deputy Administrator approval with "Central Technical Authority" concurrence (§3.c, p.2). Accident Response Group emergencies are excluded and handled under DOE O 151.1 (§3.c(2)). As of August 2026; original order. ^f5

## Views

- DOE requires safety under authorized conditions (§1). No probability of defeating malicious qualified teams is claimed. ^v1

## Summary

The order sets the nuclear explosive safety requirements that DOE/NNSA and its contractors must follow for operations with nuclear explosives. It defines who may take part in two-person operations and how they must observe each other's work (Attachment 1), when operations must stop and what review is needed before they resume, how changes are evaluated separately from the 10 CFR 830 safety-basis process, and who may grant exemptions. It cancels the 2020 edition (452.2F).

**Library inference:** make two-person integrity an informed execution protocol. Each participant needs the permissible procedure, direct visibility of the relevant action, and enough expertise to recognize a violation before completion. Two clicks on an abstract request are a much weaker arrangement.

For frontier developers, bind the approved procedure to the exact artifact, destination, permitted tools and duration; monitor the execution that follows the signatures. When a deployment's configuration or capability changes beyond its reviewed envelope, withdraw the old authorization and require review before resumption. The nuclear restart provisions are a useful pattern, but applying them to model changes requires research into what counts as a materially different capability or environment.

A technical concurrence for exceptions helps resist a local manager's convenience decision. It still sits within a senior hierarchy. The order does not supply independent control over every lawful senior decision, and its emergency exclusion means a lab adaptation must specify what controls operate during emergencies rather than merely naming an exception.

## Key numbers

- Two qualified observers; a third reader in specified conditions (Facts 1–2).
- "Lone individuals must not be allowed within the immediate vicinity (approximately 6 feet)" of a configuration requiring person-to-person coverage (Attachment 1 §4.a).
- One-point safety: no greater probability "than one in a million of producing an NE yield of greater than 4 pounds of TNT equivalent" (§7, definitions).
- Responses to independent oversight recommendations "within 90 days" (§4).

## Methods and limits

Prescriptive safety order; no measured collusion-prevention results. Distinguish person-to-person coverage from less restrictive zone coverage and dual-lock storage.
