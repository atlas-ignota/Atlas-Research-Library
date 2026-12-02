---
type: source
kind: standard
title: "MIL-STD-188-125-2: High-Altitude Electromagnetic Pulse (HEMP) Protection for Ground-Based C4I Facilities Performing Critical, Time-Urgent Missions, Part 2: Transportable Systems"
author: ["U.S. Department of Defense"]
issued: 1999-03-03
publisher: "U.S. Department of Defense"
link: "https://everyspec.com/MIL-STD/MIL-STD-0100-0299/MIL-STD-188_125-2_24889/"
report-number: "MIL-STD-188-125-2"
accessed: 2026-10-12
license: "Distribution Statement A: approved for public release; distribution is unlimited"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["HEMP hardening standards, decay and cost"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# MIL-STD-188-125-2: HEMP Protection for Ground-Based C4I Facilities, Part 2: Transportable Systems

**Provenance.** The DoD interface standard for protecting transportable systems against high-altitude electromagnetic pulse (HEMP), dated 3 March 1999. Transportable systems include shelters of the ISO-container type. Notice 1 (7 April 2005) reaffirmed it as "valid for use in acquisition" without changes (everyspec record). I read the everyspec copy, hosted on ATEC's site (`https://www.atecorp.com/getmedia/bb10ec32-42fa-453b-9e27-c4f5e65de770/mil-std-188_125-2.pdf`), especially the definitions (§3.3), general requirements (§4) and the HM/HS section (§5.15). HM/HS means hardness maintenance and hardness surveillance. I searched for it because the 2026-09-19 restart-kits dossier says the public record gives no universal re-test interval.

**Who is behind it.** DoD. The preparing activity listed in the foreword is the Defense Threat Reduction Agency. It is a military requirement document for "critical, time-urgent" C4I missions, not a commercial guide. A 2024 article by IEC SC77C's former chair says a newer Part 1 revision ("-1A") exists but is not published for public use ([[Hardening the Power System from HEMP and IEMI]]). I could not find a public revision of Part 2 beyond Notice 1.

## Facts

- Re-test interval: "Hardness surveillance/reverification testing shall be performed at intervals not exceeding seven years" (§5.15.7, p. 55). Corrective maintenance is required "if the performance of the HEMP protection degrades below the minimum requirements of this standard" (§5.15.7). ^f1
- Why surveillance is needed: "Since normal operational experience may not indicate the condition of the HEMP protection measures, thorough verification testing and hardness maintenance/hardness surveillance after deployment are necessary" (§4.1.1, p. 14). ^f2
- Re-test design: reverification results "shall be correlatable to the verification test results and shall have the same pass/fail criteria". Procedures must state "frequency of testing" (§5.15.1, p. 54). Re-verification "typically require[s] repetition of some or all of the test procedures from the original verification test program" (§3.3.17). ^f3
- Lifecycle package: a logistics support analysis must define HM/HS, supply-support, training and technical-data requirements (§5.15). A HEMP technical manual, spare parts, special tools, test equipment and training materials must be delivered with the system (§§5.15.3–5.15.6). Training must include "classroom and on-the-job training for HM/HS personnel" (§5.15.4). ^f4
- Doors and covers must meet the minimum shielding effectiveness of figure 4. Exterior doors need "A weather enclosure, environmental gasket, or other appropriate treatment ... to protect the RF seals from corrosion and exposure to blown dust and other natural elements" (§5.4.2.1). ^f5
- A ventilation waveguide-below-cutoff array must provide "at least 80 dB of attenuation at 1 GHz" (§5.5.3). This is a requirement for one penetration, not a figure for the whole enclosure. ^f6
- Testability: "Access for periodic shielding effectiveness measurements shall be provided" (§5.11). ^f7
- Scope: "there are no commercial requirements for low-risk hardening" (§6.1, p. 55). ^f8

## Facts added on 2026-10-14 — codex-1

**Reading basis.** Re-read §§4.3.5 and 4.4–4.4.3 in the existing full-text reproduction of the 1999 standard, physical PDF pp. 26–27, printed pp. 16–17. These are original standard requirements, not a statement that any shelter purchased in an award search actually passed them.

- Acceptance and verification are distinct stages. The programme includes "acceptance testing for the electromagnetic barriers and special protective measures, and verification testing of the completed and operational system" (§4.4, printed p. 17; PDF p. 27). Acceptance occurs after fabrication; verification follows protection completion and equipment installation/operational checks (§§4.4.2–4.4.3). As of the 1999 text, read 2026-10-14; original DoD standard. ^f9
- Verification must resolve deficiencies: "All deficiencies identified by the verification testing shall be corrected, retested, and shown to provide the required hardness." (§4.4.3, printed p. 17; PDF p. 27). As of the 1999 text, read 2026-10-14; original DoD standard. A shielding number or award alone does not establish this result. ^f10
- The system includes independent hardened power: "without reliance upon commercial electrical power sources" (§4.3.5, printed p. 16; PDF p. 26), in the requirement for HEMP-hardened generation and distribution sufficient for trans- and post-attack missions. As of the 1999 text, read 2026-10-14; original DoD standard. This helps explain why military shelter-and-power budget bundles are not bare-box prices. ^f11

## Views

- DoD's design objective is to minimise maintenance by design. One objective of barrier topology is "To minimize requirements for scheduled hardness maintenance and surveillance" (§5.1, list item f). ^v1

## Summary

MIL-STD-188-125-2 treats HEMP protection of a transportable shelter as a maintained system with a stated maximum re-test interval of seven years. The four-gaps dossier had said no universal interval exists; this standard (and Part 1, [[MIL-STD-188-125-1 - HEMP Protection for Ground-Based C4I Facilities - Part 1 Fixed Facilities]]) sets one as a ceiling. The detailed schedule for inspections and preventive maintenance is left to each system's HM/HS programme and technical manual. The standard also explains why: ordinary use does not reveal whether the protection still works, so it must be measured against the original verification baseline with the same pass/fail criteria. HM/HS planning, spares, test equipment and trained staff are part of the deliverable, not an afterthought.

For a restart-kit container, this means a HEMP-shielded box comes with a recurring obligation: re-verification at least every seven years, plus whatever the technical manual specifies for doors, gaskets, filters and surge devices. The custodian also needs access to someone who can run the test.

## Key numbers

- Maximum interval between hardness surveillance/reverification tests: 7 years (§5.15.7).
- WBC ventilation arrays: at least 80 dB at 1 GHz; cutoff at least 1.5 GHz (§5.5.3).

## Methods and limits

- 1999 text reaffirmed in 2005. A non-public revision of Part 1 (-1A) exists per Radasky (2024); I could not check whether the interval changed.
- The standard gives the cost of neither hardening nor re-testing.
- The figure 4 shielding-effectiveness curve did not extract as text; I have not recorded its values.
