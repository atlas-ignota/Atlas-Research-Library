---
type: source
kind: paper
title: "N-Gram against the Machine: On the Feasibility of the N-Gram Network Analysis for Binary Protocols"
author: ["Hadžiosmanović, Dina", "Simionato, Lorenzo", "Bolzoni, Damiano", "Zambon, Emmanuele", "Etalle, Sandro"]
issued: 2012
publisher: "Lecture Notes in Computer Science"
link: "https://doi.org/10.1007/978-3-642-33338-5_18"
doi: "10.1007/978-3-642-33338-5_18"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS intrusion detection evaluation and deployment evidence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# N-Gram against the Machine: On the Feasibility of the N-Gram Network Analysis for Binary Protocols

**Provenance.** Original RAID 2012 study, found by citation-led searches for real-plant anomaly detection. Read the [author-hosted proceedings PDF](https://zambo99.github.io/publication/raid2012/raid2012.pdf); DOI bib verified. Table 3 visually checked on printed p. 369 (PDF p. 16). Bib's Springer text/data-mining policy URL is not a redistribution licence, so it is not copied into a license field.

**Who is behind it.** University of Twente, Ca' Foscari Venice and Eindhoven researchers; Simionato's then-current Google affiliation is noted. Authors compare four research algorithms, including POSEIDON from overlapping authors. Independent of OT monitoring vendors, but not entirely independent of the prototypes evaluated.

## Facts
- Plant baseline: "30 days of observation" (§4.3, p. 363); 96.08% duplicate Modbus TCP payloads. As of the 2012 study; original dataset characterization. ^f1
- Detection is "at least one alert packet per attack instance" (§3.1, pp. 360–361). As of the experiment; original definition. Attack instances are a separate 163-instance corpus, not intrusions observed at this plant. ^f2
- Anagram's Table 3 row gives "157/163" at "0.00007%" packet false positives, and "163/163" at "0.002%" (p. 369). As of the experiment; original results, row/column alignment visually verified. Packet detection rates for these rows are 96.93% and 100%. ^f3
- Background splitting was "performed randomly" (§5, p. 364), approximately half training and half verification. As of the experiment; original methods, without a chronological future-traffic holdout. ^f4

## Views
- Authors argue byte-level anomaly methods work much better on repetitive Modbus than on variable SMB/RPC traffic; indiscriminate whole-stream application is unsuitable (§§5–7). ^v1

## Summary
The paper compares PAYL, POSEIDON, Anagram and McPAD across binary-protocol workloads. Its OT arm combines a thirty-day real plant background trace with a separate corpus of 163 attack instances. Those instances cover unusual or unauthorized Modbus use and malformed/protocol-error requests. They do not establish detection of every step in a real plant intrusion, stealthy engineering misuse or dangerous process manipulation using familiar values.

Anagram performed well on this unusually repetitive traffic. At the low false-positive row it detected 157/163 instances; catching every instance required a higher packet false-positive rate. PAYL and POSEIDON could reach all-instance detection only with extremely high packet false positives: 95.00% and 97.81%, respectively, in Table 3. This is evidence about algorithm/threshold tradeoffs on these data, not a commercial-product comparison.

The report's proposed alert-burden thresholds—ten per day and one per minute—are assumptions about usability, not the result of measuring operator workload. At the trace's roughly 96 incoming packets per second, a tiny packet error rate can still create repeated work. No measured triage effort or time-to-alert is supplied. Randomly mixing background streams into training and verification also leaves long-term maintenance and seasonal drift untested.

## Key numbers
- Anagram: 157/163 instances at 0.00007%; 163/163 at 0.002% packet FPR (Table 3; f3).
- Plant baseline: thirty days and 96.08% duplicate payloads (§4.3; f1).
- PAYL/POSEIDON all-instance operating points: 95.00%/97.81% packet FPR (Table 3, visually verified).

## Methods and limits
Offline research algorithms with separate attack/background corpora; random split and highly repetitive isolated network. Snort checking found no recognized attacks in the baseline alerts, but sparse Modbus signatures cannot prove benignness. No analyst-hours or latency distribution.
