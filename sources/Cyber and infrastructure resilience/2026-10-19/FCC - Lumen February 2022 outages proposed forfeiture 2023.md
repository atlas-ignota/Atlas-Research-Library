---
type: source
kind: report
title: "In the Matter of Lumen Technologies, Inc. — Notice of Apparent Liability for Forfeiture"
author: ["Federal Communications Commission"]
issued: 2023-10-17
publisher: "Federal Communications Commission"
link: "https://docs.fcc.gov/public/attachments/FCC-23-81A1.pdf"
report-number: "FCC 23-81; EB-SED-22-00034071; NAL 202432100001"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["911 outages, provider reliability duties and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In the Matter of Lumen Technologies, Inc. — Notice of Apparent Liability for Forfeiture

**Provenance.** Original public, redacted FCC NAL, adopted October 12 and released October 17, 2023. Found through searches for Lumen 911 enforcement; read event chronologies, failure analysis and proposed-forfeiture calculation. Public redactions are retained; this is not a confidential copy. Later final disposition/payment was not found in this run's bounded searches through October 19, 2026.

**Who is behind it.** FCC Commission and Enforcement Bureau using Lumen's inquiry responses and network records. An NAL alleges apparent liability and gives the company an opportunity to respond; it is not a final contested forfeiture order. The technical account includes evolving operator explanations and expressly unresolved causes.

## Facts

- South Dakota's February 17, 2022 outage ran from "5:50 AM CST" to "10:43 AM CST" (§§13–14, p.5). Two signaling-link switch cards failed on successive days; the first failure had already removed redundancy. Original FCC investigation based on operator records, not a fiber-cut-only event. ^f1
- That outage potentially affected "up to 14,339 Lumen wireline customers" but Lumen reported "no failed 911 calls during this outage" (§15, p.5). The two affected PSAPs were notified "five days after the First 911 Outage had ended" (§19, p.6). Original FCC account of Lumen's report; exposure is not failed-call volume. ^f2
- North Dakota's February 22, 2022 chronology has two phases: service disruption began "9:00 AM CST"; an SS7 link was reactivated at "10:45 AM CST"; loss of the transport path again stopped 911 traffic at "11:10 AM CST"; service resumed about "4:08 PM CST" (§§22,24–27, pp.7–9). Original investigation. The start-to-final-restoration span exceeds seven hours but includes the intervening phase change; do not describe it as one uniformly continuous blackout. ^f3
- For North Dakota, "413 calls to 911 failed to complete"; 49 appeared to be carrier test calls, leaving "364 consumer calls to 911" that did not reach a PSAP (§28, p.9). Approximately 155,792 users and 11 PSAPs were affected. Original company-derived FCC count for this event; not 413 unique emergencies. ^f4
- A technician had failed to reactivate one SS7 path after testing (§20, pp.6–7); the remaining path depended on third-party routes affected by a fiber cut and HVAC problems (§§21–26). FCC records that Lumen was "unable to explain how the outage occurred" at the precise SS7-failure level (§23, p.7) and had supplied conflicting timing explanations (§30, p.10). Original investigation, preserving causal uncertainty. ^f5
- The FCC proposed "$867,000" (§58, p.22), comprising a $474,000 base and $393,000 upward adjustment (§§52,56, pp.20–22). The base uses $1,000 for each of 364 failed consumer calls plus $10,000 for each of 11 untimely PSAP notices (§52). Original October 2023 proposed calculation; §61 permits payment or a request for reduction/cancellation. No final amount or paid receipt is established here. ^f6

## Views

- FCC finds Lumen's monitoring, training and follow-up unreasonable, including leaving an SS7 path inactive and designing the Bismarck switch as the mandatory ingress without an alternative route (§§37–45). It treats third-party transport failures as within the carrier's reliability responsibility. These are apparent-liability assessments, not a final adjudication. ^v1
- FCC increases the proposed penalty for company size, egregious notification delay and prior violations (§§53–56). Its deterrence rationale is prospective; the NAL supplies no measured estimate of how penalties change outage rates. ^v2

## Summary

The NAL investigates two distinct events rather than one generic Lumen outage. In South Dakota, successive signaling-card failures removed both SS7 paths. Lumen reported no attempted 911 calls during the resulting nearly five-hour impairment, but its notification automation and human fallback failed, leaving two PSAPs uninformed until days later. That exposure and notification violation should not become an invented count of missed emergency calls.

In North Dakota, a signaling path left inactive after testing combined with failures in the transport supporting the remaining path. Re-enabling the first SS7 path addressed the initial signaling loss, but a later transport shutdown separately prevented the Bismarck ingress switch from reaching the NG911 network. The detailed chronology matters: the more-than-seven-hour start-to-final-restoration span includes an intervening change in service state. FCC counts 413 failed calls, excludes 49 likely carrier tests and uses 364 consumer failures in the penalty calculation.

The proposed $867,000 combines failed-call and untimely-notice bases with upward adjustments. It is an NAL, not evidence of a final fine or payment. The report also documents uncertainty: Lumen revised the timing and explanation of the fiber failures and could not fully reconstruct the SS7 failure. The record thus supports both a concrete maintenance/monitoring failure account and a limit on how precisely its trigger can be asserted.

## Key numbers

- February 17: 5:50–10:43 a.m. CST; up to 14,339 exposed customers; no failed calls reported (§§13–15).
- February 22: 413 failed calls, including 49 likely test calls, leaving 364 consumer calls (§28).
- $474,000 base + $393,000 adjustment = $867,000 proposed (§§52,56).

## Methods and limits

Public redacted enforcement record and company-derived measurements. No final later disposition located by exact FCC/file/account-number searches; absence from those searches is not proof that no later unindexed action exists. Network paths, users, calls and notifications have different denominators. Most numeric findings are narrative, avoiding the need to infer flattened table alignment.
