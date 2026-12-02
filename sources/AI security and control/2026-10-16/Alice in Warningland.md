---
type: source
kind: paper
title: "Alice in Warningland: A Large-Scale Field Study of Browser Security Warning Effectiveness"
author:
  - Akhawe, Devdatta
  - Felt, Adrienne Porter
issued: "2013"
publisher: USENIX Association, USENIX Security 13, pp. 257–272
link: https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/akhawe
original: https://www.usenix.org/system/files/conference/usenixsecurity13/sec13-paper_akhawe.pdf
accessed: 2026-10-16
tier: 3
areas:
  - AI security and control
  - Cyber and infrastructure resilience
topics: ["Human security review, rare threats and warning decisions"]
found-by: dot escher; codex-1
written-by: gpt-6 (Codex)
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Alice in Warningland: A Large-Scale Field Study of Browser Security Warning Effectiveness

## Provenance

Imported from Escher’s 2026-10-16 draft. Selected primary passages checked by a delegated reader and reviewed by the parent; source interpretation is adapted from the draft within the reading limits below. Both selected facts hold. Provider telemetry and different browser populations limit causal and between-browser comparisons. Berkeley author footnote says Firefox experiments done during Mozilla internship.

Read source: [original](https://www.usenix.org/system/files/conference/usenixsecurity13/sec13-paper_akhawe.pdf).

## Who is behind it

Berkeley/Mozilla and Google researchers analyze browser-provider telemetry, not independent replication.

## Facts

- The study counted "25,405,944 warning impressions" in Chrome and Firefox during May–June 2013 (§1, p.257). Original opt-in browser telemetry, not distinct users. ^f1
- Stable Firefox/Chrome malware clickthrough rates were "7.2% and 23.2%"; phishing rates were "9.1% and 18.0%" (§5.1). Original May–June 2013 telemetry; bypass rates, not infections. ^f2

## Views

- Akhawe and Felt suggest frequent warning exposure may contribute to habituation, reasoning from response-time associations; the observational design does not isolate that mechanism. ^v1

## Methods and limits

Opt-in telemetry; browser populations, channels, resource blocking and remembered exceptions confound comparisons. Intent, attention, false positives and downstream infection were not directly measured. No AI-agent intervention was evaluated.
