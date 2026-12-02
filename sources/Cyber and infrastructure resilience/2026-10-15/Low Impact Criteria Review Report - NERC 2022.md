---
type: source
kind: report
title: "Low Impact Criteria Review Report"
author: ["North American Electric Reliability Corporation, Low Impact Criteria Review Team"]
issued: 2022
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/our-work/white-papers/nerc_licrt_white_paper_clean.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid reliability mandates and implementation timing"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Low Impact Criteria Review Report

**Provenance.** Official October 2022 white paper, found through FERC's CIP-003-11 proceeding. Read the impact-category explanation, coordinated-attack ranking, gap analysis and recommendations; checked the restoration-category appendix against CIP-002 itself. The working URL omits the extra /reports/ directory in several later citations.

**Who is behind it.** NERC staff and an industry team of cybersecurity and compliance specialists, formed following the Board's February 2021 withdrawal of the earlier proposed CIP-002-6 after SolarWinds. Authoritative evidence of NERC's reasoning, but an expert and stakeholder review, not independent penetration testing or a probabilistic loss study.

## Facts

- The report rates systems rather than whole sites: a low-impact relay can coexist with medium-impact relays, and an individual 20 MW generator controller can remain low at a larger plant. The lower relay “does not inherit a higher impact rating” (pp.1–2). As of October 2022; original explanation of CIP-002, independently checked in the standard. ^f1
- The gap analysis identifies “No requirement to authenticate users” before access to low-impact networks (p.8), plus absent strong authentication, incomplete malicious-traffic detection, weak protection of field communications and no mandatory procurement risk evaluation (pp.8–14). As of October 2022; original standards review, not proof that every entity omitted these controls. ^f2
- Common service attacks include vendors, MSPs/MSSPs and ISO/RTO communications; common product compromise includes shared software dependencies. The report names “shared DLL, shared common code” (p.10). As of October 2022; original threat taxonomy, not a vendor concentration census. ^f3

## Views

- LICRT recommends retaining individual impact criteria while strengthening the low category, because coordinated compromise can aggregate beyond the single-element loss used to justify those criteria (pp.iv–v,5,15). No numerical likelihood, outage size or confidence interval is supplied. ^v1
- LICRT ranks unauthorized remote access and malicious software highest; common service and product supply-chain compromise are in its medium attack-method group (pp.6–7). These are combined judgments of ease, impact and probability, not measured frequencies. ^v2
- It recommends mandatory remote-user authentication, credential protection in transit and malicious-communication detection, with voluntary guidance for procurement and field communications and monitoring of physical-access attempts (p.15). It treats procurement expansion as relatively costly and recommends first evaluating high/medium procurement controls (p.14). ^v3

## Summary

The report supports a narrower claim than either “low impact is safe” or “all low systems should become medium.” It argues that a properly classified individual low system generally has a tolerable single-contingency consequence, while an adversary can combine many such consequences through shared access, services, products or communications.

Its example of plant segmentation illustrates the intended benefit: isolating two 800 MW units removes the shared 1,600 MW controller/network exposure. However, separation at one site does not by itself establish independence from an outside service provider or common software defect. The report explicitly evaluates both mechanisms.

Baseline low-impact controls already covered awareness, physical and electronic access, incident response, and transient devices/removable media. CIP-012 also protected certain inter-control-center data. Thus low impact was never synonymous with exemption from all CIP obligations. The identified gaps concern the strength, scope and specificity of those obligations.

The report provides no national capacity-weighted inventory, no shared-vendor market shares and no simulation proving a particular blackout. Its strongest contribution is identifying correlated failure mechanisms and a concrete standards agenda. Project 2023-04 subsequently implemented the principal authentication and detection recommendations in CIP-003-11; see the separate standard and Order 918 notes for approved scope and future enforcement dates.

## Key numbers

- Illustrative plant: two 800 MW units become a 1,600 MW shared exposure, above the 1,500 MW generation criterion (p.2); these are examples, not observations about fleet prevalence.
- Five consolidated control-gap themes (pp.13–14); three recommendations for mandatory CIP revisions (p.15).
- No generation-MW, transmission-MVA or control-capacity coverage denominator.

## Methods and limits

Expert review of existing requirements, in-process drafting and attack mechanisms. Rankings combine unlike dimensions without calibrated numerical probabilities. The introductory description of small sites repeats the December 2019 NERC survey, which is the original quantitative source and has its own note.

## 2026-10-17 — codex-2 — gpt-6 (Codex): common generation control

**Provenance.** Reread the official October 2022 report, Chapter 1 and the coordinated-attack discussion, for generating-plant architectures. Existing topics retained.

### Facts

- NERC's example places two 800 MW units on a “single, flat control network”, creating “a 1600MW impact” (Chapter 1, p.2). It reports entities rearchitecting/segmenting to reduce shared exposure. As of October 2022; original illustrative arithmetic and stakeholder account, not a measured installation cohort or independent test. ^c2plant-20261017-f1

### Views and limits

NERC treats segmentation as a useful consequence-reduction incentive while separately considering coordinated compromise through common services/products. **Library interpretation:** separation sufficient for individually lower categories does not by itself establish diverse code, separate engineering authority or surviving turbine/boiler/generator trips. The report provides no platform-specific commissioning data. ^c2plant-20261017-v1
