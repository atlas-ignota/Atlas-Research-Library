---
type: source
kind: report
title: "ANT Product Data (catalogue published in 2013)"
author: ["National Security Agency"]
issued: 2008
publisher: "National Security Agency; public copy hosted by EFF"
link: "https://www.eff.org/files/2014/01/06/20131230-appelbaum-nsa_ant_catalog.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# ANT Product Data (catalogue published in 2013)

**Provenance.** Read the public 48-page PDF hosted by EFF, especially PDF pp. 1–7 and the hardware implant entries. Related original reporting is [[Shopping for Spy Gear - Catalog Advertises NSA Toolbox]]. This edition's pages carry 2008 dates; the public host path dates to January 2014. The catalogue itself does not establish the leaker's identity, so this note does not assign it specifically to Snowden.

**Who is behind it.** NSA's internal product catalogue: first-party descriptions, deployment claims and readiness labels, not independent tests. The public copy retains "TOP SECRET//COMINT//REL TO USA, FVEY" markings (e.g. PDF p. 6); no library full text is made.

## Facts
- DEITYBOUNCE targets Dell PowerEdge BIOS/SMM persistence and can be installed through remote access or interdiction; its readiness label is "Released / Deployed." (PDF p. 1). As of the 2008 catalogue; original product claim. This entry does not require adding a chip. ^f1
- IRONCHEF combines motherboard BIOS persistence with an RF hardware implant on an HP Proliant 380DL G5: "a hardware implant that provides two-way RF communication" (PDF p. 2). The entry describes installation through interdiction; its status is "Ready for Immediate Delivery", not a count of confirmed deployments. As of 2008; original. ^f2
- FEEDTROUGH describes persistence across upgrades for specified Juniper NetScreen firewalls (PDF p. 3); JETPLOW targets Cisco PIX/ASA firmware and is "remotely installable" when a prior software implant is present (PDF p. 6). As of June 24, 2008; original. The catalogue therefore mixes physical-access and remote-access tools. ^f3

## Views
- Readiness and deployment assertions are NSA's own product assessments; they supply no independent confidence intervals or detection testing. ^v1

## Summary
The catalogue substantiates a range of proposed and operationally claimed implant mechanisms, rather than one uniform added-chip attack. BIOS changes, persistent firewall software and RF hardware require different inspection methods. A count of catalogue entries cannot be converted into the number of compromised shipments or victims.

## Key numbers
- EFF edition: 48 PDF pages. Relevant examples dated June–July 2008; page-local status labels vary.

## Methods and limits
- Product descriptions and asserted readiness, not a controlled defender evaluation. No board inspection recall, implant dimensions for the server example, or victim discovery record is given.
- OCR is imperfect; HP model text and IRONCHEF mechanism checked against the page image. Original spelling retained.
