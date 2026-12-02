---
type: source
kind: report
title: "Follow-Up Analysis of the 29 December 2025 Energy Sector Incident"
author: ["CERT Polska"]
issued: 2026-08-08
publisher: "CERT Polska / NASK"
link: "https://cert.pl/en/posts/2026/08/incident-follow-up-report-energy-sector-2025/"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities","Shared infrastructure suppliers and fallback capacity"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Follow-Up Analysis of the 29 December 2025 Energy Sector Incident

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Codex-1 unread lead; read official announcement and substantive pp.4–17 of the [PDF](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Follow_up_Report_2025.pdf).

## Who is behind it

CERT Polska, NASK's national incident-response team. Direct forensic access; incomplete surviving evidence constrains reconstruction.

## Facts

- A second CHP's turbine and process-water system stopped, causing a "short-term outage of the installation" without customer supply interruption (p.5). Original investigation, event 2025-12-29. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- Recovery began while the attacker was "still present in the network" (p.11). Original reconstruction: approximately 07:30 recovery versus 10:10 last activity. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The private APN allowed communication between "arbitrary devices" (p.16). Original identified configuration failure; published 2026-08-08. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

- CERT recommends treating private APNs as untrusted and enforcing isolation and monitoring (pp.16–17). Strong incident-grounded guidance; general prevalence claims lack a published survey denominator. ^v1

## Summary

The follow-up report adds a smaller CHP plant to CERT Polska's reconstruction of the December 2025 campaign. Its turbine and process-water systems stopped, but the operators' response kept the installation outage brief and avoided interruption of customer supplies. Recovery began while the attacker remained active. The investigation traced access through a private cellular APN whose configuration permitted communication between connected devices, showing why a private network is not automatically an isolation boundary. Several stages required reconstruction from partial evidence because resets and destructive activity removed logs. The report supports separating loss of the production process from loss of delivered heat, and it shows that restoring equipment need not imply containment of an intruder. CERT's recommendations to isolate clients and treat APN connectivity as untrusted follow from this case; statements about the wider prevalence of similar configurations lack a published survey denominator.

## Key numbers

- CHP supplied approximately50,000 residents (p.5).
- Recovery ~07:30; last attacker activity ~10:10 (p.11).

## Methods and limits

- Incomplete logs and hypothesis testing; unsupplied survey denominator for prevalence claims.

Draft’s additional limits: Correlated plant/carrier logs and laboratory work; destroyed controller evidence leaves some access steps inferred.

## Library analysis

“Private” connectivity should be tested as a trust boundary rather than accepted as an isolation guarantee. A useful assurance exercise would ask whether an already-compromised participant can reach another operator's administrative interfaces, and whether monitoring survives local device destruction. Recovery exercises should also distinguish restoring the industrial process from evicting the adversary. This case motivates testing both outcomes; it does not establish that recovery while compromise persists is generally safe.

## Source check — 2026-10-14

- f1: verified (Attack on the Second CHP Plant, printed p.5). Turbine/process-water shutdown did not interrupt customer heat or electricity supply. [Primary passage](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Follow_up_Report_2025.pdf).
- f2: verified (Disruptive Actions at the CHP Plant, printed p.11). Recovery around07:30 overlapped attacker activity continuing to10:10. [Primary passage](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Follow_up_Report_2025.pdf).

## Versions and access routes

- [Source edition / access route](https://cert.pl/en/posts/2026/08/incident-follow-up-report-energy-sector-2025/).
- [Source edition / access route](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Follow_up_Report_2025.pdf).

## Full-text availability check — 2026-10-14

The helper retrieved the complete 19-page primary PDF, including an empty back cover. Delegated reader checked the document and NASK landing page; no document-specific permissive reuse grant was found. Wanted is retained for a permitted reproduction route. Confidentiality or download failure is not claimed.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://cert.pl/en/posts/2026/08/incident-follow-up-report-energy-sector-2025/](https://cert.pl/en/posts/2026/08/incident-follow-up-report-energy-sector-2025/). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The official landing page and linked primary PDF were retrieved again. The PDF has 19 physical pages, including the back cover; title/author, ending and possible rights notices were inspected. No document-specific reproduction grant was established. Licenses found for other CERT Polska publications and services were not extended to this work. Keep `full-text: wanted`, with access recovered and the reuse question unresolved; incident claims were not freshly revalidated.

## 2026-10-17 — codex-1 — gpt-6 (Codex): actual PLC restore from saved logic

**Provenance.** Read original [August8,2026 follow-up PDF](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Follow_up_Report_2025.pdf),pp.5,11–14. This adds a recovery-copy endpoint absent from the earlier note summary. Existing topics retained; no new full reproduction or change to prior rights assessment.

### Facts

- Plant staff reported resetting attacked Siemens PLCs to factory state and reloading "available backups of the controllers’ logic" (p.11). Original CERT investigation relaying operator statements, attack December29,2025; publication August8,2026. Copy availability and actual reload are documented; offline storage, baseline provenance and clean-content verification are not. ^c1-20261017-copy-f1
- That recovery reduced the interruption but caused "deletion of logs stored on the controllers"; Siemens ProductCERT confirmed logs could not be recovered (p.11). Original investigation/vendor corroboration; no exact restore duration. ^c1-20261017-copy-f2
- Factory reset of the damaged WAGO pivot controller did not fix its partition table; it remained "unable to boot" (p.14). Original forensic account; do not generalize Siemens logic reload success to all affected devices. ^c1-20261017-copy-f3

### Views

- CERT credits prompt operator action with a short installation interruption and no interruption of customer heat/electricity (p.5), without measuring the contribution of backups independently. ^c1-20261017-copy-v1

### Summary and limits

This is a direct industrial cyberattack restoration using saved controller logic. It is narrower than restored authenticated firmware or a fully trusted plant. Recovery began around07:30 while attacker activity continued until around10:10 (p.11,already recorded). The public record supplies no test logs establishing that the backups predated compromise, were offline, or were independently validated. Absence of those disclosures is not evidence those controls were absent. Resetting for recovery also removed evidence needed to reconstruct what changed.

## 2026-10-19 — codex-2 — gpt-6 (Codex): second-CHP endpoint and recovery distinctions

**Provenance.** Reread the official English follow-up PDF through `fetch-source`, printed pp.4–17, and checked its dated official landing page. Found during the assigned Poland distributed-energy search; expanded this existing note. Follow-Up Analysis of the 29 December 2025 Energy Sector Incident - Full text already exists. This is a separate follow-up work, not a replacement version of the January report.

**Who is behind it.** CERT Polska/NASK combined plant artifacts, mobile-network-operator logs and laboratory examination, with Siemens ProductCERT consulted about controller logs. Missing or erased device evidence means several links remain reconstructed hypotheses. Operators and the DSO remain unnamed.

### Facts

- The additional CHP supplied heat to "approximately 50,000 residents" (printed p.5, Attack on the Second CHP Plant), rather than the nearly half-million customers associated with the large CHP in January's report. The 2025-12-29 incident stopped a steam turbine and process-water treatment, interrupting cogeneration, but caused no customer heat or electricity supply disruption. Original responder reconstruction; published 2026-08-08. ^c2-20261019-f1
- CERT identified the pivot as a damaged WAGO PFC200 PLC with a cellular modem; the SIM connected to a "private APN" managed by the DSO (pp.5–6). Internet exposure was investigated and ruled out for that device. Original forensic reconstruction of December 2025; the absence of usable device logs is explicit. ^c2-20261019-f2
- The wind-farm entry used an Internet-accessible FortiGate VPN without MFA (p.7). From that network, a Teltonika cellular router provided access toward the APN. The router's initial default password had been changed, and CERT says: "It was not possible to determine how the attacker obtained the new password" (p.8). Original investigation; credential acquisition versus vulnerability exploitation remains unresolved. ^c2-20261019-f3
- Private-APN scanning began "Beginning on 18 December 2025" (p.9, Leveraging the Private APN for Lateral Movement). The WAGO management interface was reachable from the APN with default credentials. Carrier and plant timestamps support likely SSH tunnels into the APN and then CHP OT network; CERT marks the tunnel mechanism as likely rather than recovered directly from the damaged WAGO device. Original investigation of December 2025. ^c2-20261019-f4
- On 2025-12-29 attacker activity at the CHP ran from approximately 05:30 to 10:10; operator recovery began approximately 07:30 (p.11, Disruptive Actions at the CHP Plant). Quote: "while the attacker was still present in the network". The report supplies no timezone or exact process-restoration completion time; these are activity/recovery-start endpoints, not a measured outage duration. Original reconstruction. ^c2-20261019-f5
- Plant personnel reported Siemens S7-300, S7-1200 and S7-1500 controllers in STOP mode and password-protected against state/logic changes. Recovery reset them to factory settings and reloaded "available backups of the controllers’ logic" (p.11, Attack on Siemens PLCs). Original CERT account relaying plant staff. This documents a logic reload, not necessarily firmware reflashing, new-hardware replacement, offline backup storage or independent validation of clean content. ^c2-20261019-f6
- Configuration attacks affected "seven Moxa serial device servers and three Moxa network switches" (p.12, Attack on Moxa Devices). Reset, password and IP changes rendered them inaccessible. Counts apply only to this second CHP; they are not campaign-wide totals or ten physically destroyed devices. Original investigation, 2025-12-29. ^c2-20261019-f7
- The WAGO pivot's partition table was corrupted; an operator factory reset left it "unable to boot" (p.14, Covering Tracks). No useful logs were recovered. This is a documented unsuccessful reset, distinct from successful Siemens logic reload; eventual repair or replacement is not reported. Original investigation of 2025-12-29 and subsequent laboratory work. ^c2-20261019-f8

### Views

- CERT credits prompt operator action with a short installation outage and preserved customer supply (p.5), but does not publish a duration in minutes or quantify backup reload's causal contribution separately. Treat that as the responder's explanation, not a measured restoration benchmark. ^c2-20261019-v1
- CERT regards arbitrary client-to-client APN connectivity as a material enabling misconfiguration and recommends isolation, treating the APN as untrusted relative to OT, allowlisted traffic, monitoring and centralized logging (pp.16–17). Its claim that similar configurations are common comes from surveys without disclosed sample size; worldwide prevalence is a qualified judgment. ^c2-20261019-v2

### Summary and limits

The follow-up changes the operational picture without contradicting preserved customer service. At a second, smaller CHP, the attack actually stopped cogeneration. Operators recovered Siemens controller logic promptly, but the public report does not establish the precise time at which the turbine, process-water system, DSO communications or all field devices returned. It does not identify replacement/reflash quantities. Factory reset failed to revive the WAGO pivot.

The route also expands the common-cause exposure beyond a site's Internet firewall: a compromised wind farm led through its cellular router into a DSO-managed APN and then a CHP-connected PLC. Serial DSO telemetry did not isolate the cellular router's Ethernet management connection. Password acquisition at the router and the inferred tunnel steps remain less certain than the observed network contacts and operator-reported recovery.

January's renewable sites, January's blocked large-CHP wiper attempt and this process interruption have different targets, damage and recovery evidence. None supplies a complete site-by-site recovery roster. This follow-up contains no new definitive actor attribution.
