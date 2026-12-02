---
type: source
kind: report
title: "National Interoperability Field Operations Guide (NIFOG), Version 2.02"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2025
publisher: "U.S. Department of Homeland Security"
link: "https://www.cisa.gov/sites/default/files/2024-12/NIFOG%202.02_508%20FINAL%20VERSION%2012%2003%202024.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Emergency communications during prolonged outages"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# National Interoperability Field Operations Guide (NIFOG), Version 2.02

**Provenance.** CISA field reference, January 2025 edition. Read cover and selected HF, SHARES and direct-radio sections in the [Connecticut government copy](https://portal.ct.gov/das/-/media/despp/dset/cts/cisa-resources/nifog_final_03dec24.pdf). CISA downloads returned 403; browser metadata incorrectly labels the PDF Version 2.01, while its cover says 2.02. Full text wanted for a later permitted fetch.

**Who is behind it.** Federal emergency-communications agency, drawing on public-safety practitioners. An operating reference, not an outage experiment; commercial mentions do not imply endorsement.

## Facts
- SHARES supports nationwide/regional voice and data nets and HF email "with or without the conventional internet" (printed p.102, PDF p.109). As of January 2025; original program description. ^f1
- Access needs "registration with the SHARES Program Office" (p.102); eligible organizations include critical-infrastructure operators. As of January 2025; original eligibility description, not a claim of universal public access. ^f2
- Interoperability tables include "Calling Direct" (p.38) and direct tactical channels alongside repeater channels. As of January 2025; original channel reference. ^f3

## Views
- CISA advises arranging SHARES access before an emergency (p.102); operational preparation advice, without a quantified survivability claim. ^v1

## Summary
The guide establishes that an official national HF fallback exists and that critical-infrastructure organizations can be eligible. Its reference tables also distinguish direct local radio from repeater operation. It does not measure outage endurance.

Library inference: these are separate layers in a cold-start design. Direct local radio can connect nearby crews; HF can connect remote duty positions; neither designation supplies electricity, intact antennas or trained operators. A service that works without internet may still stop when its endpoint power or staffing fails.

For TQ-7, turn the program description into a testable duty-position graph. Name which sites must reach one another and which organization controls each radio. Verify enrollment, compatible equipment, frequency plans and receiving coverage before placing SHARES in a restart kit. Exercise a message that reaches the intended recipient, receives an acknowledgment and can be authenticated under the chosen service's rules. A successful transmission alone leaves those requirements unresolved.

The correct planning comparison is therefore between complete operating arrangements rather than labels. Inventory the independent power, spares, operator roster and maintenance practice at both ends. Test the local hop as well as the long-distance hop, since a remote contact is of little use if the field crew cannot reach its own operations center.

## Key numbers
- January 2025, Version 2.02, cover; SHARES description printed p.102, direct UHF channels p.38. No endurance or traffic-capacity measurements.

## Methods and limits
Reference compilation; selected relevant sections read, not the entire 192-page guide. Listed channels and program availability are not empirical survival probabilities.
