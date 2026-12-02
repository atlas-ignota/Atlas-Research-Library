---
type: source
kind: paper
title: "Redemption: Real-Time Protection Against Ransomware at End-Hosts"
author: ["Kharraz, Amin","Kirda, Engin"]
issued: 2017
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-319-66332-6_5"
doi: "10.1007/978-3-319-66332-6_5"
license: "http://www.springer.com/tdm"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience","AI infrastructure security"]
topics: ["Ransomware recovery, payment and attack-volume evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://kharraz.org/publications/raid2017redemption.pdf"
imported-from: "inbox/dot escher 2026-10-15/Redemption - Preserved Files Are Not a Clean Endpoint.md"
---

# Redemption: Real-Time Protection Against Ransomware at End-Hosts

## Provenance

Candidate from dot escher 2026-10-15/Redemption - Preserved Files Are Not a Clean Endpoint.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary author-hosted paper header, §7.1/7.2 samples and Table 3, §§7.4/7.5 overhead/user result, §8 adaptive limits and acknowledgements. Bibliographic issuance 2017 identifies the registered edition; checked passages refer to the edition dated 2017 above.

Read text: [primary edition](https://kharraz.org/publications/raid2017redemption.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-2.json).

## Who is behind it

Northeastern ransomware researchers self-evaluate; NSF/Secure Business Austria funded.

## Facts

- Training 504 samples from 12 families; tests 677 from 29; reported detection 100%,FPR0.8%, attacked/recovered file medians 5/5. "5/5" (§7.2, Table 3). As of 2017 study. Original study or issuing organization’s own account. Corpus total 1174 differs from 504+677; do not infer clean disjointness. File medians do not establish bytewise recovery oracle or eradication. ^f1

- Average application slowdown 2.6%;28 volunteers all notice ransomware alert and none approves;26 approve benign encryption. "none of the users" (§§7.4–7.5). As of 2017 study. Original study or issuing organization’s own account. Short controlled user tasks; does not measure durable alert fatigue or production acceptance. ^f2

- Adaptive slow damage is explicitly outside zero-loss guarantee. "cannot guarantee zero data loss" (§8). As of 2017 study. Original study or issuing organization’s own account. Authors discuss one file per 6 hours under combined evasions; economic ineffectiveness is their assessment, not an adaptive measured guarantee. ^f3

## Views

- Amin Kharraz and Engin Kirda: Slowing file destruction may weaken extortion and allow other defenders time to detect. §8 threat discussion; economic intuition and bounded detection design, not measured attacker adaptation. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Redemption redirects protected writes into buffered copies and detects ransomware-like I/O. The evaluation reports full detection and file recovery for tested families with modest application overhead. Its own adaptive discussion permits slow file loss, and file preservation is distinct from proving the entire endpoint clean.

## Key numbers

- Training 504 samples from 12 families; tests 677 from 29; reported detection 100%,FPR0.8%, attacked/recovered file medians 5/5. (§7.2, Table 3).
- Average application slowdown 2.6%;28 volunteers all notice ransomware alert and none approves;26 approve benign encryption. (§§7.4–7.5).

## Methods and limits

Ransomware corpus tests, Windows benign traces, benchmarks and 28 person user study; trained threshold and small platform sample limit transfer. Northeastern authors evaluate own system; NSF/Secure Business Austria funded. Windows 7 benign traces from 5 machines/two 7 day periods/65 executables; no independent artifact reproduction or clean-endpoint audit. Do not claim publisher reuse terms verified this turn.
