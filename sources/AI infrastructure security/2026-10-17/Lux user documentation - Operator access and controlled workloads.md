---
type: "source"
kind: "webpage"
title: "Lux User Guide"
author: ["Oak Ridge Leadership Computing Facility"]
publisher: "Oak Ridge National Laboratory / OLCF"
link: "https://docs.olcf.ornl.gov/systems/lux_user_guide.html"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Delivery and accreditation of secure AI infrastructure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Lux User Guide

**Provenance.** OLCF's current Lux technical guide plus its related resource/partner-access page. Read System Overview, connecting/account context, Data and Storage warnings and Kubernetes networking; the parallel reader read the resource article. Parent checked all quoted original passages. No publication date is displayed. This documentation describes a laboratory system distinct from the Oak Ridge commercial land-lease offering.

**Who is behind it.** OLCF/ORNL is the institutional operator and documentation publisher; ORNL is managed by UT-Battelle for DOE. The resource page promotes an AMD/DOE co-investment and paid access, so hardware/performance/partner claims are self-description. No signed AMD/DOE commercial agreement or independent security audit is attached.

## Facts

- The current guide says "Lux consists of 504 nodes and 4,032 GPUs", divided between Slurm and Kubernetes (System Overview). As of October 17, 2026; original technical inventory and user procedures, stronger operational documentation than the undated promotional page's future-tense deployment statement, without independently verified commissioning/utilization. ^f1
- The resource page states "OLCF will operate Lux on behalf of DOE" (Unique Partnering Opportunity on Lux). As of October 17, 2026; original operator commitment; AMD has reserved use for development/testing and may make some available to partners. ^f2
- It allocates half of annual "3.5 million node-hours" to Genesis, with the other half reserved for paid public/private use (Unique Partnering Opportunity; Flexible Allocation Dates). As of October 17, 2026; stated allocation model, not observed usage or number of government-owned weights. ^f3
- The resource page says "DOE Moderate controls allow for export-controlled applications and data" (DOE Moderate Security Controls). Moderate-Enhanced support for ITAR/PHI is presented as planned, conditional on "When available". As of October 17, 2026; original scoped security claim, not classified accreditation. ^f4
- The guide warns that filenames, job names, environment variables, scripts and other unencrypted text "must never contain sensitive or controlled information"; "If you have HIPAA or ITAR data, you will need to use our SPI resources" (Data and Storage warning). As of October 17, 2026; original operational restriction, consistent with not treating planned Enhanced support as general current permission. ^f5
- "The Lux Kubernetes nodes don’t have internet access" is followed by instructions to use the facility proxy (Kubernetes warning). As of October 17, 2026; original network procedure, so the first sentence alone is not evidence of an air gap. ^f6

## Views

- OLCF presents the AMD co-investment and flexible paid allocation as a way to broaden access and accelerate scientific AI. It does not claim that sharing a system with Genesis yields cleared-only personnel or exclusive government control of every model. ^v1

## Summary

Lux offers a concrete laboratory-hosted computing case with a stated federal operator, mixed Genesis/paid capacity and public technical instructions. The guide describes a current inventory, login/job infrastructure and service procedures. Those records are useful operational evidence, though this review did not obtain a commissioning certificate or observe a job. The related undated resource page still says deployment is forthcoming within six months; that sentence cannot establish a reliable calendar date.

The security boundary is more specific than either all-open or all-classified. OLCF says DOE Moderate controls permit export-controlled applications/data, while describing Moderate-Enhanced ITAR/PHI support as future/conditional. The guide directs HIPAA/ITAR users to separate SPI resources and restricts sensitive material in unencrypted metadata. No record read authorizes classified work on Lux.

Access is shared between Genesis and paid partners, including AMD development/testing. User-level project approval and foreign-national processing are documented separately in [[OLCF accounts and projects - Identity and export review]]. The public documents do not identify all administrators, weight custodians, tenant isolation measures, key custody or which AMD/vendor personnel can retrieve model files. Proxy-supported network access likewise differs from physical disconnection.

## Key numbers

- 504 nodes/4,032 GPUs in current guide (f1); 3.5 million annual node-hours, half Genesis/half paid in resource offer (f3). Inventory and allocation units differ.

## Methods and limits

Selected guide sections and complete related resource article read; other software sections archived without claiming they were reviewed. No issue date, final partnership contract, accreditation package or privileged-weight-access roster obtained. Resource-page future tense is preserved alongside current technical documentation.
