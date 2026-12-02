---
type: "source"
kind: "report"
title: "Electromagnetic Pulse Shielding Mitigations: Best Practices for Protection of Mission Critical Equipment"
author: ["U.S. Department of Homeland Security, Science and Technology Directorate"]
issued: "2022-08"
publisher: "DHS Science and Technology Directorate"
link: "https://www.dhs.gov/sites/default/files/2022-09/22_0902_st_emp_mitigation_best_practices.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DHS EMP shielding mitigations: best practices (2022)

**Provenance.** Official DHS guidance. Parallel reader read all substantive pp. 1–11 and notices; found following EO implementation records.

**Who is behind it.** DHS S&T with CISA, FEMA and HSSEDI contributions. Agency engineering guidance and deployment account, not an independent utility-hardening audit.

## Facts

- Prepared "In response to E.O. 13865" to guide mitigation investments (p. 1). As of August 2022; original agency output statement. ^f1
- **Installed communications quantity.** "Currently, there are 77 IPAWS shelter installations nationwide" (§2.2.2.1, p. 4; sentence fragment). Each described installation uses two linked EMP shelters, communications equipment and a generator. As of August 2022; original DHS/FEMA installation account. These are warning/broadcast facilities, not 77 substations or protected grids. ^f2
- **External dependency.** "A site may fail to maintain post-EMP operational readiness due to structural dependencies on unhardened external systems" (§2.3, p. 5; fragment). As of 2022; original engineering warning, not measured failure frequency. ^f3
- **Inspection triggers.** Inspections are recommended "prior to deployment, annually, and when configuration changes occur, including the addition of new equipment" (§2.7, p. 8; fragment). As of August 2022; guidance, not an observed maintenance program or verified full-test interval. ^f4
- Utility "control centers" hardening is repeated from EPRI 2019 (§2.2.3, p. 5), with no named sites, costs or count. Original source is [[EPRI 2019 - HEMP and the Bulk Power System]], read separately. ^f5

## Views

- DHS recommends protected points of entry, ancillary controls, external-dependency planning, spares and hardness maintenance/surveillance in addition to shielding (pp. 2–9). ^v1
- Grouped shelters can reduce inspected/maintained components and therefore labor compared with separate enclosures (p. 4). Comparative engineering argument, with no dollar estimates. ^v2

## Summary

This delivered guidance connects EO research to engineering practice. Shielding performance must be specified for the protected system, including penetrations, support equipment and dependencies. It recommends documented hardness-critical items, configuration control, preventive maintenance and trained operators.

The 77-installation example is an actual public-warning communications program as of August 2022. It demonstrates a narrower deployment endpoint than electricity-grid hardening and provides no national-grid cost evidence. Annual inspection/configuration triggers also must not be confused with a verified interval for repeating every original acceptance test.

## Key numbers

77 IPAWS shelter installations, each described with two shelters (p. 4); annual and event-triggered inspections (p. 8). No grid-wide cost.

## Methods and limits

Agency best practices and program description. No independent certification inspection, longitudinal shielding-decay series, named utility inventory or cost breakdown reviewed.
