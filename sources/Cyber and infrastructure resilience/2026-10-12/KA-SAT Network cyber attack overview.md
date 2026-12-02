---
type: source
kind: report
title: "KA-SAT Network cyber attack overview"
author: ["Viasat, Inc."]
issued: 2022-03-30
publisher: "Viasat"
link: "https://www.viasat.com/perspectives/corporate/2022/ka-sat-network-cyber-attack-overview/"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure", "Orbital data centres and space-based AI compute"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# KA-SAT Network cyber attack overview

**Provenance.** Operator's original incident account, read by the parallel KA-SAT reader. On 2026-10-12 the full-text pass checked f1, f2 and v1 against the live Viasat page; all quotes and section locations match. It added a section location to v1 and added f3 and f4 (customer scale and attack timing) from the opening and Incident Summary to support the expanded Key numbers. Full text: KA-SAT Network cyber attack overview - Full text.

**Who is behind it.** Viasat reports its own failure, investigated with Mandiant. Skylogic operated the affected consumer partition; reputational incentives apply.

## Facts
- February 24's intrusion used a "misconfiguration in a VPN appliance" and commands that "overwrote key data in flash memory" (Incident Summary). As of 2022-03-30; original operator investigation. ^f1
- The network was "fully stabilized within several days", but resetting/replacing customer modems continued; "nearly 30,000 modems" had shipped (opening; Mitigation and Restoration). As of 2022-03-30; original account. ^f2
- The attack hit "several thousand customers located in Ukraine and tens of thousands of other fixed broadband customers across Europe", while "most users were unaffected" (opening). As of 2022-03-30; operator's own count, not independently audited. ^f3
- Malicious traffic was detected "At approximately 0302 UTC on 24 February 2022"; from "approximately 0415 UTC" larger numbers of modems across much of Europe left the network "over the course of about 45 minutes" (Incident Summary). As of 2022-03-30; operator timeline. ^f4

## Views
- Viasat treats the incident as confined to one consumer partition; its directly managed government/mobility services were reportedly unaffected (opening; Mitigation and Restoration). ^v1

## Summary
A trusted management plane disabled geographically dispersed modems. Stabilizing the central network did not reconnect every endpoint. Factory resets or replacement equipment could restore service; no physical component damage was identified.

Viasat's account, published five weeks after the 24 February 2022 attack, describes two phases. First, a denial-of-service flood came from compromised SurfBeam2 modems and customer equipment inside Ukraine, starting around 03:02 UTC, which made it hard for legitimate modems to stay online. Second, from about 04:15 UTC, tens of thousands of modems across Europe dropped off the network within roughly 45 minutes and did not try to reconnect. Forensics with Mandiant traced this to a ground-based intrusion: the attacker used a misconfigured VPN appliance to reach the trusted management segment, moved laterally, and then sent legitimate management commands to many residential modems at once. Those commands overwrote key flash-memory data, so the modems could not join the network, though they were not permanently broken.

The damage was confined to one consumer-oriented partition, run for Viasat by Eutelsat's subsidiary Skylogic under a transition agreement after Viasat bought the wholesale business. Viasat says its directly managed mobility and government users on KA-SAT, and users on its other networks, were unaffected. It found no evidence that the satellite, ground infrastructure, end-user data, firmware images or the supply chain were compromised. The core network was largely stable within hours and fully stable within days, but customer restoration ran through wholesale distributors: some modems were fixed by over-the-air updates, and nearly 30,000 replacements had been shipped by 30 March. Viasat withheld technical details of its mitigations because the investigation was still open.

## Key numbers
- Nearly 30,000 replacement modems shipped by March 30 (Mitigation and Restoration); f2.
- Several thousand affected customers in Ukraine and tens of thousands elsewhere in Europe (opening); f3.
- Attack traffic from about 0302 UTC; mass modem drop-off from about 0415 UTC over about 45 minutes (Incident Summary); f4.

## Methods and limits
Vendor forensics, without a complete customer-restoration endpoint or independent service audit. The containment claim concerns network scope, not downstream economic effects. Customer counts are given only as "several thousand" and "tens of thousands", and the page gives no date by which all affected customers were back online. Technical details of the mitigations were deliberately withheld, and the investigation was described as ongoing at publication.

## 2026-10-16 — codex-1 — gpt-6: dispersed-modem recovery

**Provenance.** Re-read the original Viasat HTML and a verified helper extraction. Existing topics retained. The author's restoration language needs a narrower reading than a count of installed replacement devices.

### Facts

- Viasat says some modems received over-the-air updates; replacements were chosen where these were insufficient to restore functionality promptly (opening restoration paragraph). Exact phrase: “where such updates are insufficient to timely restore functionality”. As of March 30, 2022; original operator account. It gives no separate number successfully recovered remotely. ^f20261016brick1
- The operator reports no physical/electronic damage and says modems could be restored via a “factory reset” (Incident Summary). As of March 30; original operator claim. No end-user procedure, bootloader requirements, bench success rate or recovery labour is disclosed; do not translate the phrase into proof that ordinary customer reset-button attempts succeeded. ^f20261016brick2
- Nearly 30,000 refers to shipments to distributors, not completed installations or a final bricked-device count (Mitigation and Restoration). Viasat says the modems were “not permanently unusable” (Incident Summary). As of March 30; original account. ^f20261016brick3

### Views and limits

- Viasat says it enhanced product security but withholds technical mitigation details during the investigation. This establishes a claimed response, not a verified firmware-signing or immutable-bootloader change. ^v20261016brick1

**Recovery fields.** Most-customer restoration and the slowest tail remain undisclosed. Several-day network stabilization is a different endpoint. Distributors coordinated end-user recovery; the report does not allocate hardware, shipping or installation costs. See [[AcidRain - A Modem Wiper Rains Down on Europe]], [[Viasat Annual Report 2022 - KA-SAT financial disclosure]] and the subsequent ENERCON recovery material for complementary evidence.
