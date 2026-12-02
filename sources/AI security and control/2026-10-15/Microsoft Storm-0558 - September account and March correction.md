---
type: source
kind: post
title: "Results of Major Technical Investigations for Storm-0558 Key Acquisition"
author: ["Microsoft Security Response Center"]
issued: 2023-09-06
publisher: "Microsoft"
link: "https://www.microsoft.com/en-us/msrc/blog/2023/09/results-of-major-technical-investigations-for-storm-0558-key-acquisition/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Results of Major Technical Investigations for Storm-0558 Key Acquisition

**Provenance.** Read the preserved September text and March 12, 2024 addendum. The former msrc.microsoft.com URL is the same work. Compare [[Review of the Summer 2023 Microsoft Exchange Online Intrusion]].

**Who is behind it.** Microsoft investigates its own signing-key loss. Its first-party technical access and reputational interest both matter; no crash dump or underlying logs are supplied.

## Facts

- The September account declared "Our technical investigation has concluded" and attributed key exposure to a crash dump and compromised engineer (opening/Key acquisition). Original operator explanation as of September 6, 2023. ^f1
- The March addendum says "we have not found a crash dump containing the impacted key material" and revises the race-condition and debugging-process explanations (March 12 update). Original correction; 188 calendar days after September 6. ^f2

## Views

- Microsoft retained the engineering-account/debugging-environment explanation as its leading hypothesis and said customer impact had not changed (March update). Unquantified hypothesis, not established key provenance. ^v1

## Summary

This correction changes causal confidence and mechanism, not the published victim count. The original already admitted that retention prevented direct proof of exfiltration, but still asserted the dump's existence and movement. The later update concedes that no dump containing the key had been found. An unchanged victim count does not settle whether the entry route has been understood or closed.

## Key numbers

- September 6, 2023→March 12, 2024: 188 days; July 11 initial incident disclosure→March 12: 245 days (dates in this article).

## Methods and limits

The provider does not explain the correction's timing; the CSRB report independently records its repeated questioning. Keeping both accounts prevents the operator addendum from being mistaken for a fully voluntary or complete causal resolution.
