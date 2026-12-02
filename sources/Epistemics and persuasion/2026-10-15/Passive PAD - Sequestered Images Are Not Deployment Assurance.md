---
type: source
kind: report
title: "Face Analysis Technology Evaluation (FATE) Part 10: Performance of Passive, Software-Based Presentation Attack Detection (PAD) Algorithms"
author: ["Ngan, Mei","Grother, Patrick","Hom, Austin"]
issued: "2023-09-19"
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.IR.8491"
doi: "10.6028/nist.ir.8491"
report-number: "NIST IR 8491"
accessed: 2026-10-15
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://nvlpubs.nist.gov/nistpubs/ir/2023/NIST.IR.8491.pdf"
imported-from: "inbox/dot escher 2026-10-15/Passive PAD - Sequestered Images Are Not Deployment Assurance.md"
---

# Face Analysis Technology Evaluation (FATE) Part 10: Performance of Passive, Software-Based Presentation Attack Detection (PAD) Algorithms

## Provenance

Candidate from dot escher 2026-10-15/Passive PAD - Sequestered Images Are Not Deployment Assurance.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary NIST PDF cover/citation history, Executive Summary, §1.2.4, §§3.1–3.3, Table 17 p.20 and demographic summary. Bibliographic issuance 2023-09-19 identifies the registered edition; checked passages refer to the edition dated 2023-09 above. The DOI helper truncates the report subtitle; the cover establishes the full title and the same NIST IR 8491 identity. Its September 19 registry date is editorial approval; the cover says September 2023.

Read text: [primary edition](https://nvlpubs.nist.gov/nistpubs/ir/2023/NIST.IR.8491.pdf). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

NIST biometrics evaluators; acknowledgments include DHS, IARPA and Johns Hopkins APL contributions.

## Facts

- The evaluation covers 82 prototype algorithms from 45 developers, using archived face imagery held at NIST. "82 prototype algorithms from 45 developers" (Executive Summary p.1; PDF text line 87). As of 2023-09. Original study or issuing organization’s own account. Offline software PAD using conventional 2 D still/video imagery; excludes hardware and real-time interaction methods. ^f1

- Table 17’s minimum individual APCER for type-4 still-image evasion is 0.62 ±0.04 when BPCER=0.01. "0.62 ± 0.04" (§5.2, Table 17, printed p.20; text lines 1367–1376). As of 2023-09. Original study or issuing organization’s own account. APCER is attack misclassification; BPCER is bona-fide misclassification. These are algorithm-level errors at a set operating point, not fraud prevalence. ^f2

## Views

- NIST favors uniform repeatable offline evaluation but explicitly says it cannot capture all operational aspects (§1.2.4). Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

NIST’s large offline PAD comparison measures a difficult classification problem with substantial attack-type dependence. The type-4 evasion example remains poor even at a fixed bona-fide error rate. Offline repeatability improves comparability but leaves live acquisition, user interaction and end-to-end authentication outside the experiment.

## Key numbers

- The evaluation covers 82 prototype algorithms from 45 developers, using archived face imagery held at NIST. (Executive Summary p.1; PDF text line 87).
- Table 17’s minimum individual APCER for type-4 still-image evasion is 0.62 ±0.04 when BPCER=0.01. (§5.2, Table 17, printed p.20; text lines 1367–1376).

## Methods and limits

Common sequestered images evaluated by submitted prototype software, with APCER/BPCER tradeoffs. Failed processing is treated as attack detection with score +1 (§3.3). Submitted prototypes are not a deployment census. Training overlap was not resolved in inspected sections. Demographic BPCER uses a common threshold near 3% on White males; it is not a full fairness audit.
