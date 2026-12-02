---
type: "source"
kind: "report"
title: "Mitigating Attacks Against Uninterruptible Power Supply Devices"
author: ["Cybersecurity and Infrastructure Security Agency","United States Department of Energy"]
issued: "2022-03-29"
publisher: "CISA and U.S. Department of Energy"
link: "https://www.cisa.gov/resources-tools/resources/cisadoe-insights-mitigating-attacks-against-uninterruptible-power-supply-devices"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Mitigating Attacks Against Uninterruptible Power Supply Devices

**Provenance.** Joint CISA/DOE warning, found while tracing the March 2022 UPS disclosures; complete two-page PDF and publication page read. The page is archived. The coauthor is DOE, not NSA; an NSA/CISA OT advisory appears only among further resources.

**Who is behind it.** U.S. cybersecurity and energy agencies reporting awareness of malicious access and recommending operational controls. No named victims, incident details or public technical forensics are supplied; no connection to a specific CVE is established.

## Facts

- The agencies say they are “aware of threat actors gaining access to a variety of internet-connected uninterruptible power supply (UPS) devices” (p.1), often via “unchanged default usernames and passwords”. As of March 29, 2022; original government observation of actual access, rather than a hypothetical or lab vulnerability. ^f1
- Responsibility may sit with “IT, building operations, industrial maintenance, or even third-party contract monitoring service vendors” (p.1). As of March 2022; agency operational description, not measured prevalence across organizations. ^f2
- UPS loads may be as large as “a data center” (p.1). As of March 2022; equipment-scope description. The warning supplies no victim count, intrusion dates, verified service outage, equipment-damage record, or evidence that the observed accesses used TLStorm. ^f3

## Views

- CISA/DOE urge “immediately removing management interfaces from the internet” (p.1, Act Now), inventorying devices and changing defaults. For exceptional internet-access requirements they recommend VPN, MFA and strong passwords; no intervention-effect estimate is given. ^v1

## Summary

The warning establishes that unauthorized access to internet-connected UPS devices was being observed by U.S. agencies in March 2022. It identifies unchanged default authentication as a common route and recognizes a potentially fragmented ownership boundary: equipment may be managed by IT, facilities, maintenance teams or third-party monitors. This matters for inventories and incident response because the server-security team may not own the power-control interface.

Its evidence is narrower than later retellings sometimes imply. It gives no named target, case count, first-access date, outage, malicious power-switching action or destroyed equipment. It does not say TLStorm was exploited. Recommendations focus on removing direct exposure, using compensating controls where remote access is necessary, strengthening account controls and following incident-response procedures. The document should be read alongside original vulnerability research for mechanisms, rather than treated as corroboration of each mechanism or physical consequence.

## Key numbers

- No incident count, damage amount or outage duration is published.

## Methods and limits

- Brief agency awareness statement with no public sampling or investigation method.
- Confirms reported access; leaves attacker actions and physical endpoints unknown.
