---
type: source
kind: post
title: "Analysis of TeleBots’ cunning backdoor"
author: ["Cherepanov, Anton"]
issued: 2017-07-04
publisher: "ESET WeLiveSecurity"
link: "https://www.welivesecurity.com/2017/07/04/analysis-of-telebots-cunning-backdoor/"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared-provider compromise and cascading service failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Analysis of TeleBots’ cunning backdoor

**Provenance.** Original ESET analysis read through its [official Ireland crosspost](https://blog.eset.ie/2017/07/04/analysis-of-telebots-cunning-backdoor/); canonical endpoint was intermittently unavailable.

**Who is behind it.** Cherepanov is an ESET malware researcher. Vendor telemetry and binary analysis supply evidence; ESET markets defensive software.

## Facts
- ESET found "at least three updates that contained the backdoored module" (Tale of a malicious update): April 14, May 15 and June 22. As of 2017-07-04; original binary inspection. ^f1
- The backdoor reused the supplier's "regular update check requests" (same section). As of 2017-07-04; original code analysis. ^f2

## Views
- Cherepanov assumes source-code access but explicitly reports no server forensic examination; the access route remains an inference here. ^v1

## Summary
Trusted accounting software became a remote delivery channel for destructive malware. Legitimate updates interspersed with backdoored releases complicate simple infected-version counts.

## Key numbers
- At least three compromised updates in 2017 (f1).

## Methods and limits
Binary comparison and command analysis. Server evidence is separately documented in [[The MeDoc Connection]]. This work establishes supplier compromise, not downstream downtime.

## Other versions

- [Official alternate edition or crosspost 1](https://blog.eset.ie/2017/07/04/analysis-of-telebots-cunning-backdoor/)

