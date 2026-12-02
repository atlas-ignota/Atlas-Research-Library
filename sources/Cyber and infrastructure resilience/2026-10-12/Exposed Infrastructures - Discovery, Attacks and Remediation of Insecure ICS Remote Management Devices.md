---
type: source
kind: paper
title: "Exposed Infrastructures: Discovery, Attacks and Remediation of Insecure ICS Remote Management Devices"
author: ["Sasaki, Takayuki","Fujita, Akira","Gañán, Carlos H.","van Eeten, Michel","Yoshioka, Katsunari","Matsumoto, Tsutomu"]
issued: 2022-05
publisher: "2022 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP46214.2022.9833730"
doi: "10.1109/SP46214.2022.9833730"
accessed: 2026-10-14
license: "https://doi.org/10.15223/policy-009"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Exposed industrial devices and owner notification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Exposed Infrastructures: Discovery, Attacks and Remediation of Insecure ICS Remote Management Devices

**Provenance.** Primary paper; found through notification research. Read discovery and notification sections. On 2026-10-12 the full-text lane replaced the bibliographic fields with `bib` output (verified, not retracted; IEEE licence policy-009). Because the note is `full-text: unavailable`, the same pass set it to tier 2. `bib` reports an open version in the TU Delft repository (http://resolver.tudelft.nl/uuid:ed7095bd-a3d5-43a4-a709-445d5bb348be). Its cover forbids redistribution (see Methods and limits), so `unavailable` stands.

**Who is behind it.** Yokohama, NICT and Delft security researchers; government-assisted campaign.

## Facts

- Operator tracing used "Facility names and/or locations on WebUIs." plus pictures/maps, search and WHOIS geography (§VI.A, p. 2387). Original; 2020–2021. ^f1
- Device funnel: 890 discovered → 531 selected → 352 attributed → 317 phone attempts → "212 (67%)" reached, representing 93 operators (Table V, p. 2388). Original; same period. ^f2
- Follow-up found devices "reduced by 58%" when responsible staff were reached; switchboard-only 23%, unnotified 13% (§VI.C, p. 2389; Fig. 9 through March 2021). Original. ^f3

- Re-read §§VI.A–E in the published repository copy while investigating 30/90-day fixes. These are ICS remote-management devices, not a PLC-only population. Table VI, printed p. 2389, separates completed self-reported changes under "Operators deployed the mitigation" from plans and changes already made before notification. After the notices, operators reported firmware updates for 14/212 devices (7%) managed by 10/93 operators (11%), network access controls for 26/212 devices (12%) managed by 11/93 operators (12%), stronger passwords for 56/212 devices (26%) managed by 29/93 operators (31%), and facility-name removal for 46/212 devices (22%) managed by 21/93 operators (23%). Original 2020–2021 campaign self-reports; actions overlap and cannot be summed. ^f4

- The follow-up method "did not check the firmware versions" (§VI.C, printed p. 2389) and did not test password updates. Original methodological disclosure. Thus the firmware and password figures are reported actions, not independently confirmed repairs. Latest firmware was already claimed for 122/212 devices before notification (Table VI), so 14/212 is not a patch-success rate among devices specifically confirmed to have vulnerable firmware. ^f5

- Table VI records firmware-update barriers including "No contract" with the integrator: seven devices operated by three operators; six devices/three operators lacked budget, and six devices/two operators lacked a person able to handle the issue. For network access controls, the current operational setup prevented changes for 34 devices/18 operators (§VI.B/Table VI, printed pp. 2388–2389). Original respondent explanations, not a causal analysis of CISA's cohorts. ^f6

## Views

- Authors favor direct engagement; no causal effect isolated. ^v1

## Summary

Facility metadata bypasses ISP-only attribution. Notifications ran October 13, 2020–January 29, 2021. Names/signatures tracked IP churn. Disappearance could mean filtering **or name deletion**; passwords/firmware unverified.

## Key numbers

- Attribution 352/531=66.3%; responsible contact 212/531=39.9% (calculated from f2).
- Four-person team; up to 21 calls/operator (§VI.E).

## Methods and limits

Selected Japanese devices; nonrandom controls. Table VII does not reconcile with f3. No reproduction: cover requires consent, "not permitted to download, forward or distribute".

## Versions

[Repository published copy](https://repository.tudelft.nl/file/File_d9f1af9e-30ad-49fe-83fe-c2a630befbeb); PDF also prints DOI 10.1109/SP46214.2022.00076; bibliographic reconciliation pending.

## Notification clocks and reported actions added 2026-10-14

**Timing limit.** Notices ran October 13, 2020–January 29, 2021 (§VI.A, printed p. 2387); Figure 9 tracks calendar-date scans through March 2021. It does not align each device to first responsible-owner receipt. Neither the 58% scan-disappearance endpoint nor Table VI yields a 30/90-day repair share. Name removal alone can break follow-up tracking, and 29% of devices changed IP address (§VI.C).

**Unresolved internal arithmetic.** Table VII, printed p. 2390, gives confirmed/response cells 45/46, 18/35, 63/90 and 9/41. They sum to 135/212 = 63.7%, which is not reconciled in the read sections with Figure 9's 58%. The prose calls 46 respondents operators, but the table's total matches the device count of 212 rather than the operator count of 93. Retain the authors' endpoint and units as stated rather than inventing a corrected rate.

Full-text reproduction remains unavailable because of the repository notice already recorded above. This pass read the browser-rendered PDF without adding a library reproduction.
