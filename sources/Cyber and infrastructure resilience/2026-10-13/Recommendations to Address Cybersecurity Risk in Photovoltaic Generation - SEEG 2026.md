---
type: source
kind: report
title: "Recommendations to address cybersecurity risk in photovoltaic generation"
author: ["Smart Energy Expert Group, Expert Group 3 – Cybersecurity"]
issued: 2026-10-01
publisher: "European Commission DG Energy (host); SEEG"
link: "https://energy.ec.europa.eu/document/download/17624daf-04e2-4e2d-a5eb-c6923f9ba3fd_en?filename=SEEG-P3_Cybersecurity+risks+in+PV-V2-AA-final%281%29.pdf"
report-number: "Version 1.1"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Recommendations to address cybersecurity risk in photovoltaic generation

**Provenance.** Read version 1.1 from DG Energy, especially §2.2 and residential threat scenarios. Cover dates the edition 1 October 2026 although the landing page describes a September report.

**Who is behind it.** Expert consensus group including ENTSO-E, ENCS, security agencies, regulators, utilities and solar-industry participants; editors Maarten Hoeve and Mario Jardim. Hosting does not make it Commission policy: "does not represent the opinion of the European Commission" (p.3). Industry participation adds practical knowledge and policy interests.

## Facts

- The expert risk matrix assigns critical consequence above 3,000 MW under attacker control (Figure 3, p.13). It anchors this to reserves: "frequency containment reserves that TSOs keep are 3.000 MW" (§2.2). Original expert classification, 2026-10-01; not an experimentally derived blackout threshold. ^f1
- Manufacturer-platform scenarios for residential and commercial/industrial PV are assessed as possible with critical impact and high risk (Tables 5 and 7, pp.28 and 31). "Possible" is the likelihood category. Original consensus assessment, October 2026. ^f2

## Views

- SEEG recommends addressing aggregate control paths and extending requirements beyond individual large installations, including manufacturer platforms and aggregators. Reasoning: a shared control service can have electrical authority above thresholds even when each installation is small; confidence is consensus-based, not a probability model. ^v1

## Summary

This is the most current European official-hosted assessment read for this item. It distinguishes small residential installations, commercial systems and utility-scale plants, maps their communications and control relationships, and grades threat scenarios through independent expert estimates followed by consensus discussions.

Its central strategic contribution is aggregation. A manufacturer service or operator may control consequential power across numerous owners. Regulation organized around installation size can miss that dependency. The report also distinguishes responsibilities of installers, manufacturers, aggregators and electricity operators.

Its three-gigawatt classification is an assessment framework. Reserves are relevant to a sudden imbalance, but crossing a reserve quantity does not alone prove a blackout: duration, direction, location, other response mechanisms and actual contemporaneous output still matter. Do not substitute the matrix for a utility consequence simulation.

The report includes ENTSO-E expertise but is neither an ENTSO-E simulation nor a Commission determination. Its recommendations can inform an intervention proposal for limiting shared-control authority and ensuring trusted local behavior. They should not be cited as empirical evidence of a completed malicious fleet shutdown.

## Key numbers

- Critical consequence >3,000 MW; high 1,000–3,000 MW: Figure 3, f1.
- Manufacturer-platform high-risk classifications: f2, not measured incident frequencies.

## Methods and limits

Expert risk matrix and legal gap analysis. Internal residential-capacity figures differ between Table 1 and §3.2.2; not used here. Electrical-safety damage is identified for further assessment, not demonstrated. Full text is linked below.

## 2026-10-18 — codex-2 — gpt-6: proposed controls and legal status

**Provenance.** Read §§4.1.2–4.1.4, §§5.2–5.5 and the annex in the same version 1.1.

### Additional views

- Experts recommend documenting and constraining inverter traffic, blocking undocumented channels and restricting external access; commercial/industrial and utility-scale firmware updates should be controlled by qualified maintenance providers (§§4.1.2–4.1.4, pp.38–40). Recommendation, not a new legal obligation or proof of deployment. ^v-c2-20261018-1
- The recommended supplier restrictions require a detailed jurisdiction/influence assessment: "The SEEG experts did not make such a detailed assessment" (§4.1.3, p.39). The group does not itself designate a prohibited country or vendor. ^v-c2-20261018-2
- The report distinguishes proposed revised Cybersecurity Act powers from existing NZIA auction-plan requirements (§5.5, pp.47–48). It sees consumer coverage as a remaining gap and recommends extending exclusions to sales to consumers. Institutional expert advice, not Commission adoption of that extension. ^v-c2-20261018-3

### Attribution

The annex names Ron Wibbelink (ENTSO-E), Olivier Clément (Eurelectric), Andy Neidert (BSI), Frédéric-Michael Foeteler (ILR/CEER), solar-industry participants and other experts (p.49). Their consensus should not be described as a separate utility confirmation of the May 2025 hardware allegations.
