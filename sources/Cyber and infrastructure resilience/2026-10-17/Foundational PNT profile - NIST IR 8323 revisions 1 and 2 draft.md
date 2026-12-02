---
type: "source"
kind: "report"
title: "Foundational PNT Profile: Applying the Cybersecurity Framework for the Responsible Use of Positioning, Navigation, and Timing (PNT) Services"
author: ["Bartock, Michael","Lightman, Suzanne","Li-Baboud, Ya-Shian","McCarthy, James","Reczek, Karen","Brule, Joseph","Meldorf, Karri","Northrip, Doug","Scholz, Arthur","Suloway, Theresa"]
issued: "2023-01-31"
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.IR.8323r1"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
doi: "10.6028/nist.ir.8323r1"
report-number: "NIST IR 8323r1; related revision 2 initial public draft"
status: "unreviewed"
standing: "noncanonical"
---

# Foundational PNT Profile: Applying the Cybersecurity Framework for the Responsible Use of Positioning, Navigation, and Timing (PNT) Services

**Provenance.** Read revision 1's frontmatter, executive summary and protection/testing material at pp.44–47; searched the risk-management and response sections. Also read revision 2 draft's frontmatter and selected holdover/testing passages. Official CSRC pages checked on October 17, 2026: [r1 final](https://csrc.nist.gov/pubs/ir/8323/r1/final), [r2 initial public draft](https://csrc.nist.gov/pubs/ir/8323/r2/ipd). The helper abbreviated r1's title and omitted byline authors; full title and authors are restored from the document, as allowed by the worker instructions.

**Who is behind it.** NIST researchers with MITRE contributors, implementing the federal responsible-PNT program. Cross-sector risk-management guidance rather than electric-relay engineering validation.

## Facts

- Revision 1 says the profile "is voluntary" and neither defines mandatory practices nor carries statutory authority (executive summary, p.1). As of January 2023; original scope statement. ^f1
- It recommends testing by "removing the primary time source" and checking accuracy plus phase/frequency steps or ramps against both server and downstream needs (§4.2.4, pp.46–47). As of r1; original recommended acceptance/periodic test, not a published successful installation test. ^f2
- The r2 page identifies an "Initial Public Draft" released May 6, 2026; comments closed July 6 (CSRC publication page). As of October 17, 2026; original publication status. It is not treated here as a final replacement for r1. ^f3
- The r2 draft says alternate/complementary sources must be "tested and enabled in advance" of disruption (PR.IR-04, pp.53–54). As of May 2026 draft; recommendation, not observed adoption. ^f4

## Views

- NIST recommends holdover, complementary sources with dissimilar failure modes, redundant components, anomaly detection and explicit fail-safe/fail-secure behavior (r1 pp.44–47; r2 pp.34–35, 52–54). Neither edition specifies a universal electric-sector holdover duration. ^v1

## Summary

The profile translates PNT risk into a framework for identifying dependent functions and sources, protecting timing systems, detecting anomalies, responding and recovering. Its central operational recommendation is to test what downstream applications actually experience when primary time disappears or changes. Maintaining a clock signal is insufficient if it contains an unacceptable phase step, drift, calendar error or misleading quality indication.

Revision 1 remains the final edition found. The 2026 initial draft aligns the document with CSF 2.0, including governance, while retaining source-diversity, holdover and end-to-end testing recommendations. The draft is retained as a version of this work, not a separate independent source.

This profile supports utility-specific requirements and acceptance tests. It does not state which deployed relay blocks, the remaining fault-clearing coverage, or the number of substations fitted with tested backups.

## Key numbers

- R1 final: January 31, 2023; r2 draft release: May 6, 2026; comments closed July 6, 2026. No fleet endurance or adoption denominator.

## Methods and limits

Framework-to-PNT mapping and technical recommendations; no original attack trials or compliance survey. Bibliographic helper also verified the r2 DOI but returned line-number-contaminated title and one author; draft title/byline are taken from the actual PDF.

## Versions

- [Original February 2021 edition](https://doi.org/10.6028/NIST.IR.8323), listed by CSRC as superseded; not independently read.
- [R1 final](https://doi.org/10.6028/NIST.IR.8323r1), January 2023.
- [R2 initial public draft](https://doi.org/10.6028/NIST.IR.8323r2.ipd), May 2026; byline adds Nakia Grayson and differs from r1. The PDF's printed DOI omits the .ipd suffix; CSRC's canonical record supplies it.
