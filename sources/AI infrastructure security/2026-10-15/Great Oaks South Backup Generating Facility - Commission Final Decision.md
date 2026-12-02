---
type: "source"
kind: "legislation"
title: "Great Oaks South Backup Generating Facility Small Power Plant Exemption: Commission Final Decision"
author: ["California Energy Commission"]
issued: "2021-12-08"
publisher: "California Energy Commission"
link: "https://efiling.energy.ca.gov/GetDocument.aspx?DocumentContentId=74743&tn=240902"
report-number: "CEC-800-2021-001-CTF; 20-SPPE-01; TN 240902"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Great Oaks South Backup Generating Facility Small Power Plant Exemption: Commission Final Decision

**Provenance.** CEC's adopted decision, docketed December 10, effective December 8, 2021; found through a search for generator fuel-storage permits. Read the project description, capacity findings and relevant emergency-operation discussion, not all environmental appendices. The source repeats applicant/EIR engineering specifications within an original regulatory decision.

**Who is behind it.** State energy siting regulator deciding a small-powerplant exemption for SV1, LLC. Engineering values largely originate with the applicant and staff's environmental review; this is neither an independent endurance test nor proof of the site's current installed equipment.

## Facts

- The maximum combined IT and building demand on the worst-case day is 99.0 MW: "would not exceed 99.0 MW" (decision p.5, PDF p.11). As of December 2021 design; repeats Final EIR Appendix A. The denominator includes cooling and ancillary loads. ^f1
- Thirty-six tenant-load generators and three separate life-safety units are specified: "A total of 39 onsite diesel-fired Backup Generators" (p.5). As of design; repeats EIR project description. The tenant units have 3.25-MW peak and 2.5-MW continuous ratings; peak nameplate should not be substituted for useful continuous facility power. ^f2
- Each tenant generator has a 9,200-gallon above-ground tank, sufficient for "at least 30 hours of backup generation" at maximum building demand (p.6, PDF p.12). As of design; decision repeats EIR pp.3-8 and Appendix D p.11. This is a stated design reserve, not observed uptime or a statutory 30-hour limit. ^f3
- Generators are "electrically isolated from the electrical transmission grid" and cannot deliver electricity offsite (p.6). As of design; repeats EIR. Their useful function is sustaining this facility after utility loss. ^f4
- The applicant limits annual readiness testing/maintenance to "no more than 20 hours per year per" engine (pp.6–7); the decision separately describes operation upon utility-service failure (p.6). As of decision; original conditions/design description based on application. The 20-hour figure is not an emergency outage endurance ceiling. ^f5

## Views

- CEC concludes that, with the specified mitigation and exemption conditions, this 99.0-MW project qualifies for the small-powerplant exemption (findings and conclusions, pp.71–73). This is a legal/environmental judgment, not a guarantee that all generators will start or run for 30 hours. ^v1

## Summary

The decision documents a large data centre designed to continue operating after loss of grid supply. Its stated full-demand diesel reserve is at least 30 hours. Separating tenant generators from life-safety generators, and facility demand from peak equipment nameplates, prevents inflated estimates of useful compute power. The emergency plant cannot export to the transmission grid, so disconnecting utility supply does not imply disconnecting the generator-to-load circuit.

Stored fuel provides a lower-dimensional engineering question than annual permitted testing hours: available usable gallons divided by fuel burn at the actual facility load, conditional on successful transfer, cooling, fuel handling and generator availability. The record supplies the applicant's endurance specification; it does not verify tank fill levels on a future incident date, supplier resupply commitments, current modifications or performance of a particular AI workload.

## Key numbers

- 99.0 MW maximum combined IT/building demand; p.5, f1.
- 36 tenant generators plus three life-safety units; p.5, f2.
- 9,200 gallons per tenant unit; at least 30 hours at maximum building demand; p.6, f3.
- 20 hours per engine per year proposed testing/maintenance, not emergency endurance; pp.6–7, f5.

## Methods and limits

Regulatory engineering/design record, not an operational test. The source's own stated endurance is retained without reconstructing it from peak ratings. The stated continuous ratings imply 36 x 2.5 + 3 x 0.5 = 91.5 MW, below the separately stated 99.0-MW worst-case building demand. This run did not reconcile that apparent design-record tension; retain the 30-hour figure as the decision's stated specification, not validated full-demand output. This older general data-centre record is not a representative census of 2026 AI campuses.
