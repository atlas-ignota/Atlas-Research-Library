---
type: source
kind: report
title: "NIS Supplementary Guidance and CAF Overlay for DGE Sector"
author: ["Ofgem"]
issued: 2023-08-01
publisher: "Ofgem"
link: "https://www.ofgem.gov.uk/sites/default/files/2024-02/NIS%20Supplementary%20Guidance%20and%20CAF%20Overlay%20for%20DGE%20Sector_TLPWhite.pdf"
license: "Open Government Licence, excluding logos; Crown copyright 2023"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity cyber-risk regulation and implementation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Ofgem CAF overlay - physical protection boundaries and mechanical layers

**Provenance.** Ofgem’s sector overlay, original publication1 August 2023; accessed edition v3.0 dated6 February 2024 in revision history, an accessibility revision. Read introduction, selected access/segregation/vulnerability/recovery sections, Objective E and framework-mapping passages. Ofgem CAF overlay - physical protection boundaries and mechanical layers - Full text archives the 339-page document; most of it was not closely read.

**Who is behind it.** Ofgem’s Cyber Security Team/Cyber Regulation, informed by inspection experience and sector consultation. Objective E was developed with protective-security input. This is supervisory interpretation; annexed third-party framework text is a reference mapping.

## Facts

- Good-practice indicators and Ofgem’s interpretations are “provided on a non-binding basis” (§1.3, p.8). Basic Profile had been expected by May 2020 and operators were expected quickly to move beyond it (§1.3, p.7). Original guidance, historical expectation rather than measured attainment. ^f1
- Objective E explicitly excludes physical security of supported generation/transmission/distribution plant, naming “turbines, conductors and transformers” (p.275). It covers physical security of the network/information-system components supporting the essential function. Original guidance as of the accessed 2024 edition. This is a scope boundary, not an exemption from all other UK safety/security law. ^f2
- Annex E-2 includes MITRE “M0805 Mechanical Protection Layers” and examples of “interlocks, rupture disk, release values, etc” (Table4, p.307; source’s spelling retained). It describes protection against property/equipment/human/environmental damage. This repeats [MITRE’s mitigation](https://attack.mitre.org/mitigations/M0805/), whose original was not separately read in this run. It is not a standalone mandatory-installation clause. ^f3

## Views

- Ofgem uses risk-specific profiles and evidence to illustrate outcome attainment; segregation, redundancy, vulnerability mitigation and recovery/testing are recurring control families (selected B4/B5 sections). The layered mechanical mitigation in Annex E does not establish that an installed protection must be nonprogrammable or immune to software override. ^v1

## Summary

The overlay explains what reasonable evidence may look like for GB energy operators. Its introduction expressly qualifies the indicators and interpretations as non-binding, while operators remain subject to statutory security duties and the obligation to have regard to guidance.

Two physical-security meanings must be separated. Objective E protects network/information-system components against physical access and hazards; it excludes the supported turbines, conductors and transformers. The cross-framework appendix nevertheless includes mechanical protection layers and safety-instrumented systems. That inclusion shows such defences appear in the regulator’s reference landscape, not that every covered asset must install a specified interlock. No verified clause requiring a software-independent equipment-damage layer was found in the selected sections or whole-text searches.

## Key numbers

- Accessed v3.0 revision2024-02-06; original final publication2023-08-01.
- 339pages archived; focused reading identified above.

## Methods and limits

M0805’s identity and description checked in original extracted text. Its adjacent CAF-column association was not verified: layout extraction remained ambiguous and the screenshot backend returned no image. No numeric or mapping claim depends on that alignment. Annex E repeats MITRE; the original mitigation and incorporated standards remain separate evidence.
