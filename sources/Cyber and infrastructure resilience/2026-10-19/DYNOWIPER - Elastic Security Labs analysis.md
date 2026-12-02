---
type: source
kind: post
title: "DYNOWIPER: Destructive Malware Targeting Poland's Energy Sector"
author: ["Elastic Security Labs"]
issued: 2026-02-06
publisher: "Elastic Security Labs"
link: "https://www.elastic.co/security-labs/blog/dynowiper"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial cyberattacks and manual service continuity"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# DYNOWIPER: Destructive Malware Targeting Poland's Energy Sector

**Provenance.** Vendor analysis found through responder searches; read helper text. [Alternate site route](https://security-labs.elastic.co/security-labs/dynowiper).

**Who is behind it.** Elastic Security Labs; independent code analysis and tests promote its own product. Campaign history repeats [[Energy Sector Incident Report – 29 December]].

## Facts

- Elastic "independently analyzed a DYNOWIPER sample from open sources" (DYNOWIPER Details). Its sample corresponds to CERT's version A; original analysis, February 6, 2026. ^f1
- Elastic says it "was not the EDR solution used in this incident" (How Canary Protection Works). Its successful canary-protection test is separate from CERT's incident evidence. ^f2

## Views

- Elastic recommends behavioral protection and verified offline backups (Recommendations); operational advice, not an account of completed Polish recovery. ^v1

## Summary

The examined Windows wiper enumerates local/removable drives, corrupts file contents and deletes files; its version includes a reboot stage. Elastic tests detecting canary-file modification. The independent contribution is sample analysis and a vendor test. Site counts, FortiGate access, attribution and the large-CHP EDR outcome repeat CERT, rather than provide corroborating field measurements.

## Key numbers

One independently analyzed sample (DYNOWIPER Details).

## Methods and limits

No disclosed incident-response role or field-device recovery measurements.

## Full-text availability

plain "All rights reserved" and no reuse licence: footer says "All Rights Reserved".
