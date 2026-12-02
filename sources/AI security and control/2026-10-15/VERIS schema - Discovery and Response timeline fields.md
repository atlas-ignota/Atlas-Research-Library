---
type: source
kind: standard
title: "VERIS: Discovery and Response"
author: ["Verizon RISK Team", "VERIS Framework"]
publisher: "verisframework.org"
link: "https://verisframework.org/discovery.html"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# VERIS schema: Discovery and Response timeline fields

**Provenance.** The "Discovery & Response" page of the schema documentation for VERIS (Vocabulary for Event Recording and Incident Sharing), retrieved with `fetch-source` and read in full in this session. The page is undated. Found while looking for cyber incident schemas that record detection and containment times as fields.

**Who is behind it.** VERIS was created by Verizon's RISK team. It underpins Verizon's Data Breach Investigations Report and the public VERIS Community Database (VCDB), which is coded from news reports. It is a vendor-maintained schema, offered free. The page documents the schema; it does not measure how often the fields are filled.

## Facts
- VERIS tracks five milestones, "not all of which are applicable to every incident": "First malicious action", "Initial compromise", "Data exfiltration", "Incident discovery" and "Containment/restoration" (Incident Timeline). ^f1
- Timeline fields are spans between phases, not timestamps: "Most recently, we changed from collecting a timestamp for each phase to a timespan between phases (which is how it was originally)" (Incident Timeline). For example, "Time to discovery" is "Initial compromise TO incident discovery" and "Time to containment" is "Initial compromise TO containment/restoration", each recorded as a unit plus a number (Time to discovery; Time to containment). ^f2
- Only the year of the incident date is required, so the record can be shared anonymously: "only the year is required; day, month, and time are optional. We recommend that organizations record the exact date and time when using VERIS for internal incident tracking" (Incident date, Developer notes). ^f3
- Discovery method is a single-select field ("If more than one discovery method was involved, select the primary (or first) means of discovery"). VERIS gives its purpose as showing "the detective capabilities and readiness of the organization" (Discovery Method). ^f4
- Root cause ("control_failure") and corrective action ("corrective_action") are free-text fields (Root Causes; Corrective Actions). ^f5
- A known design flaw is disclosed: because unit and value are separate, stats run on one unit miss records entered in another. "If we ran stats on incidents where the unit was 'months or years,' this would not be included because VERIS would treat it as 'days.'" (Additional Guidance). ^f6

## Views
- The VERIS authors say time-framing an incident "yields extremely useful metrics about threat actors and their actions, security readiness, resiliency, and response of victims" (Incident Timeline). They give no measure of how often these fields are known. ^v1
