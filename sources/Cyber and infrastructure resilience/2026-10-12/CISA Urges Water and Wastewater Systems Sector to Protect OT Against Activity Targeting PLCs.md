---
type: source
kind: webpage
title: "CISA Urges Water and Wastewater Systems Sector to Protect OT Against Activity Targeting PLCs"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2026-07-30
publisher: "Cybersecurity and Infrastructure Security Agency"
link: "https://www.cisa.gov/news-events/alerts/2026/07/30/cisa-urges-water-and-wastewater-systems-sector-protect-ot-against-activity-targeting-plcs"
accessed: 2026-10-12
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# CISA Urges Water and Wastewater Systems Sector to Protect OT Against Activity Targeting PLCs

**Provenance.** CISA's contemporaneous alert, read in full through its [official GovDelivery copy](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/422e63c). The canonical CISA page was inaccessible to this browser. This is the agency's own publication, not secondary coverage.

**Who is behind it.** US critical-infrastructure cybersecurity agency giving an operational warning and mitigations. The short public alert does not disclose incident-level forensics, a named actor or AI involvement. Its official GovDelivery copy was rechecked in full during the 2026-10-12 July-count reconciliation.

## Facts

- Actors "modified passwords to lock out operators" and "disconnected the PLCs by changing their IP addresses" (opening paragraph). As of 2026-07-30; original CISA observations of exposed-controller targeting. ^f1
- Effects included "boil water notices and sustained manual operations" (second paragraph). The alert also warns that undocumented cellular modems installed by operators or integrators can expose OT (third paragraph). As of 2026-07-30; original agency effects report and exposure warning. ^f2

## Views

- CISA urges immediate removal of direct PLC exposure, secure mediated remote access, changed defaults and clean controller backups. Its reasoning is that hidden external connections create risk even at mature organizations. No quantitative confidence or effect estimate is provided. ^v1

## 2026-10-17 — codex-2 — gpt-6

**Provenance.** Re-read the complete [official GovDelivery copy](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/422e63c), obtained through fetch-source. This is another reading of the same alert, not a separate work.

### Facts

- CISA explicitly includes "cellular modems" installed by operators, vendors or integrators in the observed targeting, warning they may escape routine attack-surface scans (third substantive paragraph). Original agency warning as of July 30, 2026; no modem-vendor totals, firmware survey or gateway exploit is identified. ^c2-cellular-20261017-f1

### Views

- CISA recommends a VPN or gateway for operational remote access, removal of direct PLC internet access and source-IP allowlisting (mitigation list). This is agency guidance, not evidence that any private APN has been provisioned, or a measured outcome of this intervention. ^c2-cellular-20261017-v1
