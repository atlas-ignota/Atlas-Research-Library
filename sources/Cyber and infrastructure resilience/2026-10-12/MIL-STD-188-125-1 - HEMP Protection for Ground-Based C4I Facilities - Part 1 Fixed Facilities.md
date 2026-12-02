---
type: source
kind: standard
title: "MIL-STD-188-125-1: High-Altitude Electromagnetic Pulse (HEMP) Protection for Ground-Based C4I Facilities Performing Critical, Time-Urgent Missions, Part 1: Fixed Facilities"
author: ["U.S. Department of Defense"]
issued: 1998-07-17
publisher: "U.S. Department of Defense"
link: "https://everyspec.com/MIL-STD/MIL-STD-0100-0299/MIL-STD-188_125-1_24887/"
report-number: "MIL-STD-188-125-1"
accessed: 2026-10-12
license: "Distribution Statement A: approved for public release; distribution is unlimited"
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

# MIL-STD-188-125-1: HEMP Protection for Ground-Based C4I Facilities, Part 1: Fixed Facilities

**Provenance.** The DoD interface standard for HEMP protection of fixed facilities, dated 17 July 1998. It superseded MIL-STD-188-125A (15 February 1994), and Notice 1 (7 April 2005) reaffirmed it "valid for use in acquisition" (everyspec record). I read the everyspec PDF (`https://everyspec.com/MIL-STD/MIL-STD-0100-0299/download.php?spec=MIL-STD-188_125-1.024887.pdf`), focusing on the definitions (§3.3), shielding requirements (§5.3) and the HM/HS section (§5.15). HM/HS means hardness maintenance and hardness surveillance. Companion: [[MIL-STD-188-125-2 - HEMP Protection for Ground-Based C4I Facilities - Part 2 Transportable Systems]].

**Who is behind it.** DoD. Implementation guidance is in MIL-HDBK-423, which is not publicly distributed. A 2018 AMEREM overview by Engility and DTRA authors describes "major changes" being made to this standard, including a new appendix on small shield enclosures ([[AMEREM 2018 - Nuclear Environments and Effects Standards - An Overview]]). A 2024 article says the revised -1A "is not published for public use" ([[Hardening the Power System from HEMP and IEMI]]).

## Facts

- Re-test interval: "HS/reverification testing shall be performed at intervals not exceeding seven years" (§5.15.7, p. 45). ^f1
- Definition: HS/reverification testing is "Testing conducted at prescribed intervals during the operational phase of the facility life cycle for evaluating whether the HEMP protection measures continue to provide the required HEMP hardness". It "typically require[s] repetition of some or all of the test procedures from the original verification test program" (§3.3.19). ^f2
- Re-test results "shall be correlatable to verification test results and shall have the same pass/fail criteria" (§5.15.1, p. 44). ^f3
- "Preventive maintenance and inspection procedures shall be designed to be implemented at the organizational maintenance level" (§5.15.2, p. 44). Spare hardness-critical items must be labelled with DD Forms 2639/2640 (§5.15.3). ^f4
- "The facility HEMP shield, with all POE protective devices installed, shall provide at least the minimum shielding effectiveness shown on figure 1" (§5.3.1). POE means point of entry. Ventilation waveguide-below-cutoff arrays must have a cutoff of at least 1.5 GHz and a length "sufficient to provide at least 80 dB attenuation at 1 GHz" (§5.5). ^f5
- Scope: "Low-risk HEMP protection is military unique ... there are no commercial requirements for low-risk hardening" (§6.1). ^f6

## Views

- DoD: the standard's purpose is "to standardize design, construction, and test of HEMP protection subsystems for these facilities and to thereby ensure the quality and durability of the protection" (§6.1). ^v1
