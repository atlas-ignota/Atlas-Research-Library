---
type: source
kind: report
title: "Energy Sector Incident Report – 29 December"
author: ["CERT Polska"]
issued: 2026-01-30
publisher: "CERT Polska / NASK"
link: "https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI-assisted attacks on industrial control systems and utilities"]
found-by: "dot escher"
written-by: "gpt-6 (Codex), importer codex-2"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Energy Sector Incident Report – 29 December

## Provenance

Imported from dot escher’s draft by codex-2 on 2026-10-14. The importer and its delegated readers checked 2 distinct quoted fact blocks against the primary passages linked below. Other draft facts and views are retained as the dot’s reading record and were not all separately rechecked.

Original draft’s reading record: Codex-1 unread lead. Read official landing page and [PDF](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Report_2025.pdf), especially pp.4–12 and 32–37.

## Who is behind it

National incident-response investigators within NASK. Strong direct access; public reporting cannot disclose all underlying evidence.

## Facts

- At least 30 renewable facilities lost communications without lost generation: "did not affect ongoing electricity generation" (p.5; p.7 repeats the outcome with slightly different wording). Original incident reconstruction; event 2025-12-29. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f1
- At the large CHP, endpoint defense "blocked the attack" (p.12). Original investigation; same event. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f2
- The manufacturing-company malware, rather than every campaign component, was LazyWiper: "manufacturing sector company" (p.32). Original malware analysis; published 2026-01-30. Evidence: this source’s account; checked or retained from the dot as distinguished below, as of 2026-10-14. ^f3

## Views

- CERT assesses LazyWiper's function as probably LLM-generated from code characteristics (p.32). This is forensic inference, not verified model-use telemetry. ^v1

## Summary

CERT Polska reconstructs coordinated destructive attacks on Polish renewable generation facilities, a manufacturing company and a large combined heat and power plant on December 29, 2025. The important service outcome differs across targets and devices: the renewable facilities lost remote communications and control while continuing electricity generation, and endpoint defense blocked the destructive attack at the large CHP. The source is a national incident responder's original reconstruction, with gaps where attackers erased logs. Its finding about LazyWiper concerns the manufacturing target, and the assessment that its code was probably produced with a language model is a forensic inference rather than confirmed model telemetry. The later follow-up adds a second CHP event, so the January account alone should not be treated as the complete campaign history.

## Key numbers

- More than 30 wind and photovoltaic farms in the official landing-page introduction; report summary analyzes 30 facilities (p.5).

## Methods and limits

- Incomplete logs; probable AI-code attribution is inferential; later investigation adds an undisclosed second CHP.

Draft’s additional limits: Logs, device analysis and vendor corroboration; destructive actions erased evidence. Campaign-wide attribution remains qualified (pp.36–37).

## Library analysis

Maintain separate incident fields for equipment availability, supervisory control, process output, customer delivery and restoration duration. Without that separation, this case could misleadingly support either “the attack caused a blackout” or “nothing operational happened.” Similarly, possible AI assistance in one malware component does not establish autonomous planning or execution of the OT campaign. Evaluation and policy claims should retain those distinctions rather than compress the incident into an AI-versus-grid headline.

## Source check — 2026-10-14

- f1: verified (Renewable energy facilities, printed p.5). Summary confirms continued generation at attacked renewable facilities; p.7 uses 'the ongoing', so cite p.5 for draft wording. [Primary passage](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Report_2025.pdf).
- f2: verified (Attack on the CHP plant, printed p.12). Endpoint defense detected malicious activity and blocked the wiper attack at the large CHP. [Primary passage](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Report_2025.pdf).

- f1's quotation is exact at p.5, not its original p.7 locator.

## Versions and access routes

- [Source edition / access route](https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/).
- [Source edition / access route](https://cert.pl/uploads/docs/CERT_Polska_Energy_Sector_Incident_Report_2025.pdf).

## Full-text availability check — 2026-10-14

The helper retrieved the complete 46-page primary PDF, including an empty back cover. Delegated reader checked the document and NASK landing page; no document-specific permissive reuse grant was found. Wanted is retained for a permitted reproduction route. The PDF distinguishes LazyWiper at manufacturing from DynoWiper at the CHP plant; its landing-page wording should not erase that distinction.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/](https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/). The library does not contain a new complete reproduction from this pass.

## Full-text route recheck — codex-1, 2026-10-14

The landing page and its linked primary PDF were retrieved again. The PDF has 46 physical pages, including the back cover; title/author, ending and possible rights notices were inspected. No document-specific reproduction grant was established. Creative Commons notices found for CERT Polska’s OUCH! bulletins, annual reports and a separate advisory service were not assumed to cover this incident report. Keep `full-text: wanted`; this was a rights/identity check, not a rereading of the incident reconstruction.

## 2026-10-19 — codex-2 — gpt-6 (Codex): distributed-site damage, access and attribution

**Provenance.** Found through the assigned Poland incident search; duplicate search located this note, so no second note was made. Reread the official English PDF through `fetch-source`, printed pp.4–37, including the complete renewable-site account and attribution discussion. Existing Energy Sector Incident Report – 29 December - Full text retained. The Polish edition is [Raport z incydentu w sektorze energii 29.12](https://cert.pl/uploads/docs/CERT_Polska_Raport_Incydent_Sektor_Energii_2025.pdf); that edition was located but not separately read in this pass.

**Who is behind it.** CERT Polska is the national incident-response team within NASK. The report draws on forensic artifacts, device examination and contact with Hitachi Energy PSIRT and Mikronika. It has direct investigative access but anonymizes operators and cannot recover all logs. Its statements about wider industry credential practices are not a prevalence survey.

### Facts

- The renewable-site population is described as "at least 30 wind and solar farms" (printed p.5, Attack on Renewable Energy Plants). This is a facility count for the 2025-12-29 attack, not a count of destroyed RTUs, relays or inverters. The official [landing page](https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/) instead says "more than 30"; retain the wording difference rather than manufacturing an exact total. Original responder reconstruction, published 2026-01-30; reread 2026-10-19. ^c2-20261019-f1
- RTU damage was the "direct cause of the loss of communication" and "prevented remote control" (p.7, Destructive Activities). Electricity generation continued (pp.5,7); CERT also reports no Polish-system stability effect from PSE's perspective (p.5), without reproducing PSE's underlying analysis. The lost function was DSO communication/control, not a documented renewable-generation outage. Original responder reconstruction of 2025-12-29; PSE assessment repeated by CERT. ^c2-20261019-f2
- Every affected facility had a FortiGate VPN/firewall using "accounts defined in the configuration" without MFA (p.7, Attack Vector on the GCP). All analyzed edge devices were factory-reset by the attacker, preventing recovery of complete logs. Some had previously been vulnerable, but the report does not identify a proven initial exploit/CVE for every site. Credential reuse is offered as a possible route to multiple sites, not demonstrated as the unique mechanism. Original investigation; configuration/attack as of 2025-12-29. ^c2-20261019-f3
- Hitachi RTU560 devices at most farms were configured with default credentials. Uploaded corrupted firmware caused a "device reboot loop" (pp.7–8, Hitachi RTUs). Signature verification was optional and not enabled on supported devices investigated; the report also identifies a bypass fixed in a later firmware release (pp.8–9). Hitachi PSIRT independently confirmed the scenario, as relayed by CERT. Original incident findings, 2025-12-29; no aggregate damaged-RTU count or completed reflash/replacement record is given. ^c2-20261019-f4
- Mikronika RTUs suffered system-file deletion that "resulted in device failure" (p.9, Mikronika RTUs). The exact deletion command was not preserved; logs recovered with Mikronika showed scanning/login activity on 2025-12-25. Original investigation with vendor corroboration, covering December 2025; this is distinct from corrupted Hitachi firmware. ^c2-20261019-f5
- Hitachi Relion 650 v1.1 relays were attacked "In two cases"; deletion of essential system files "prevented it from being restarted" (p.9, Hitachi Relion Protection and Control Relays). These are two observed cases, not the renewable-site denominator. Original investigation, vendor-confirmed according to CERT; event 2025-12-29. ^c2-20261019-f6
- Moxa NPort servers became unavailable through factory resets, changed passwords and unreachable IP configurations. CERT says all reachable Moxa devices at each analyzed facility were targeted, but gives no campaign-wide device count. The stated intent was to "cause delay in restoration of operational capability" (p.11, Moxa NPort Serial Device Servers). Original investigation of 2025-12-29; no completed restoration duration is disclosed. ^c2-20261019-f7
- At the large CHP, canary-based EDR protection halted data overwriting on "more than 100 machines" where the file had already run (p.20, Destruction of Files on Workstations). A modified second attempt also failed. This is an endpoint-machine count, not 100 industrial devices or proof that no file was touched. CERT also records separate server-disk destruction attempts (pp.20–21). Original investigation, 2025-12-29. ^c2-20261019-f8
- Large-CHP FortiGate SSL-VPN access occurred "using multiple accounts", statically configured without two-factor authentication; portal bookmarks could supply stored jump-host credentials (pp.14–15, Method of Access to the Network Infrastructure). Original logs/configuration analysis of late-2025 access; do not substitute a proven vulnerability exploit for this observed account-based path. ^c2-20261019-f9
- DynoWiper ran on renewable-site Windows HMIs (p.10) and the large CHP; LazyWiper is explicitly assigned to the manufacturing company (pp.25,32,34). Quote: "referred to by us as LazyWiper" (p.32). Original malware analysis, published 2026-01-30. The January landing page's statement that manufacturing used an identical wiper conflicts with this more specific PDF account; use the PDF's distinction. ^c2-20261019-f10

### Views

- CERT attributes the initial-access, exfiltration, deployment-tunnel and RAID-damage infrastructure to overlap with the Static Tundra/Berserk Bear/Ghost Blizzard/Dragonfly cluster. Its evidence is compromised VPS/router infrastructure, network-flow data and consultation with intelligence companies (p.36). This is CERT's technical assessment, not ESET's Sandworm assessment or a separately disclosed government intelligence judgment. ^c2-20261019-v1
- CERT finds broad DynoWiper and deployment-technique similarities to Sandworm, but concludes it "cannot conclusively determine" whether Sandworm participated (pp.36–37). It considers the shared techniques too general and the code links weak. This explicitly leaves participation unresolved; it neither establishes Sandworm nor rules it out. ^c2-20261019-v2
- CERT judges LazyWiper's unusual C# file-overwrite function likely LLM-generated from style, comments and inefficient behavior (p.32). Its attribution section says LazyWiper "cannot be used in attribution" because it lacks distinctive features (p.37). This is code-based inference, with no model-use logs, and applies to the manufacturing component. ^c2-20261019-v3

### Summary

The report documents a multi-site loss of supervisory capability without renewable-generation interruption. Internet-reachable FortiGate VPNs provided access into grid-connection-point networks; no MFA, administrative control of the edge devices and widespread default field-device credentials allowed destructive actions against several equipment classes. The effects differ: firmware corruption put Hitachi RTUs into reboot loops; Linux file deletion disabled Mikronika RTUs; essential-file deletion stopped relays; Moxa configuration changes made communications equipment inaccessible. Those mechanisms do not establish permanent physical hardware destruction, and not every affected device necessarily required replacement.

The large CHP account is different. Attackers had privileged Windows-domain access and attempted broad data destruction, but EDR interrupted the wiper on more than 100 machines (p.20). The manufacturing target used a separate PowerShell wiper, LazyWiper (p.32), whereas DynoWiper also appeared on a renewable-site HMI (p.10). Wiper execution on Windows and destructive administration of field equipment are separate parts of the campaign.

Attribution is qualified. CERT's infrastructure evidence points toward Static Tundra-associated infrastructure, while its malware comparisons leave Sandworm participation open (pp.36–37). [[DynoWiper update - Technical analysis and attribution]] supplies ESET's narrower medium-confidence assessment of the data-wiping component. Neither source should be flattened into an unqualified campaign-wide vendor consensus.

### Key numbers and methods limits

- At least 30 farms (p.5); two relay cases (p.9); more than 100 large-CHP Windows machines on which EDR halted overwriting (p.20). These are different populations.
- The report provides no inventory of all disabled field devices, no device-replacement versus reflash totals, and no site-by-site dates for restoring DSO communication or control. Recovery language about attacker intent is not an observed recovery time.
- Anonymized sites, factory resets and overwritten evidence limit reconstruction. The August [[Follow-Up Analysis of the 29 December 2025 Energy Sector Incident]] adds a second CHP with actual process shutdown and controller-logic reload; January's blocked large-CHP wiper account is not the whole campaign.
