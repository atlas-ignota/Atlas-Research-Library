---
type: source
kind: report
title: "Electromagnetic Pulse (EMP) Protection and Resilience Guidelines for Critical Infrastructure and Equipment"
author: ["National Coordinating Center for Communications (NCC)", "Cybersecurity and Infrastructure Security Agency (CISA)"]
issued: 2019-02-05
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/sites/default/files/publications/19_0307_CISA_EMP-Protection-Resilience-Guidelines.pdf"
report-number: "Version 2.2"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Electromagnetic Pulse (EMP) Protection and Resilience Guidelines for Critical Infrastructure and Equipment (CISA/NCC, v2.2, 2019)

**Provenance.** DHS guidance (version 2.2, 5 February 2019) from the National Coordinating Center for Communications, published by CISA. It defines four EMP protection levels for infrastructure owners. I found it while searching for HEMP hardening costs, and read the overview, the Level 4 (MIL-STD-based) section, Appendix B (product classes and prices) and Appendix H (HF-site worked costs).

**Who is behind it.** A DHS communications-resilience centre. The document says it "do[es] not endorse any referenced product". Appendix B nonetheless lists vendors and their price ranges, which come from vendor material or catalogues as of 2018. It frames itself as a response to the EMP Commission's recommendation that DHS spread mitigation knowledge.

## Facts

- Four levels: "Level 1: Lowest cost; longer mission outages permitted", "Level 2: Only hours of mission outages are permitted", "Level 3: Only minutes of mission outages are permitted" (Table 1). Level 4 draws "heavily on MIL-STD-188-125-1 and the accompanying implementation guidance provided in MIL-HDBK-423". ^f1
- Life-cycle HM/HS (hardness maintenance and hardness surveillance) is "included in the facility planning, design, and construction phases to assure that hardness features stay intact over the life cycle of the protected facility and systems" (Level 4, item 5). Level 3 includes "Institute IEC level hardness maintenance & surveillance (HM/HS)" (Table 1 / Level 3 list). ^f2
- Built-in monitoring: "A built-in test capability should be installed to at least qualitatively monitor for EM shield leakage", with antennas outside and inside the shield. A crawl space under the shield floor is recommended "to enable inspection for floor plate defects due to maintenance or corrosion and shielding effectiveness testing" (Level 4, item 11). ^f3
- Shield spec: "3-6 mm thick welded steel sheeting, which provides at least 80 dB of shielding". CISA recommends extending MIL-STD-188-125-1's "generally 80 dB up to 1 GHz" requirement "to 10 GHz, which will also protect against the IEMI threat" (Level 4, items 6 and 3). IEMI means intentional electromagnetic interference. ^f4
- Configuration: "If the shield is maintained over time, the EM barrier greatly simplifies interior system upgrades and configuration management ... This shifts the focus of system configuration control to maintaining the integrity of the EM barrier" (Level 4). ^f5
- Price ranges for Faraday containers: "Prices typically range from a few dollars to several hundred dollars ... Custom engineered cases can cost between $10K-$40K with deployable system solutions offering onboard power, interfaces and thermal management ranging from $40K to over $100K" (Appendix B, p. B-2). Welded aluminium Faraday cases cost "$787 - $1171 dollars in July 2018" (p. B-3). ^f6
- Worked HF-radio-site example: Level 2 materials cost "$630" over Level 1. Level 3 materials cost "over $7,000", mostly "a Faraday cage for the equipment ... assumes that it costs $6,000 together with the necessary accessories" (Appendix H, Tables H-2, H-3). ^f7

## Views

- NCC/CISA: "It is not necessary or financially feasible to harden all systems and infrastructure to survive and operate through an EMP event." It recommends a defence-in-depth approach that increases protection progressively (Appendix B). ^v1
- NCC/CISA: Level 1 measures, such as unplugging backup equipment, "can protect offline and spare equipment from the initial EM effects for little to no cost" (Appendix B). ^v2

## Summary

The guidelines turn MIL-STD-188-125 into a ladder of four levels for civilian owners. Two points matter for restart kits. First, offline storage is the cheap route: equipment disconnected and kept in a Faraday enclosure is protected for little cost, and the guide prices containers from hundreds of dollars (briefcase size) to $10k–40k (custom engineered cases) and $40k–100k+ (deployable systems with power and thermal management). These are vendor-range figures, not audited prices, and none covers a full ISO-container shelter certified to MIL-STD-188-125-2. Second, at the top level, protection must be maintained: HM/HS is designed in from the start, built-in leak monitoring is recommended, and the floor must be inspectable for corrosion.

## Key numbers

- Faraday containers: custom cases $10k–40k; deployable systems $40k to over $100k (Appendix B, as of 2018–2019).
- HF-site example: Level 2 +$630; Level 3 about $7,340, of which the Faraday enclosure is $6,000 (Appendix H).
- Shield target: at least 80 dB, recommended to 10 GHz (Level 4).

## Methods and limits

- Guidance, not measurement. Prices are indicative and vendor-sourced. No HM/HS running costs or re-test intervals are given.
