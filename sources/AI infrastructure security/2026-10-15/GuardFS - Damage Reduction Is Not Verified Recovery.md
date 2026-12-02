---
type: source
kind: paper
title: "GuardFS: A file system for integrated detection and mitigation of Linux-based ransomware"
author: ["von der Assen, Jan","Feng, Chao","Huertas Celdrán, Alberto","Oleš, Róbert","Bovet, Gérôme","Stiller, Burkhard"]
issued: "2025-09"
publisher: "Journal of Information Security and Applications"
link: "http://dx.doi.org/10.1016/j.jisa.2025.104078"
doi: "10.1016/j.jisa.2025.104078"
arxiv: "2401.17917v1"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Ransomware recovery, payment and attack-volume evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2401.17917v1"
imported-from: "inbox/dot escher 2026-10-15/GuardFS - Damage Reduction Is Not Verified Recovery.md"
---

# GuardFS: A file system for integrated detection and mitigation of Linux-based ransomware

## Provenance

Candidate from dot escher 2026-10-15/GuardFS - Damage Reduction Is Not Verified Recovery.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary served arXivv 1 header/byline, §6.3.1/Table 6, Algorithm 1 description, §6.3.3/Table 7, funding. Reviewed edition: 2401.17917 v1. Bibliographic issuance 2025-09 identifies the registered edition; checked passages refer to the edition dated 2024-01-31 above.

Read text: [primary edition](https://arxiv.org/html/2401.17917v1). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-2.json).

## Who is behind it

UZH/Cyber-Defence Campus researchers self-evaluate; armasuisse/UZH-funded.

## Facts

- Across eight ransomware samples,5-second DEL+OBF mean loss 703 kB versus 7425152 kB no defense. "Data Lost (in kilobytes)" (Table 6; §6.3.1). As of Preprint edition labeled Jan 31 2024. Original study or issuing organization’s own account. Only one experiment per defense/sample; observation ends at most 5 minutes after encryption starts. These are preserved-content outcomes. ^f1

- Oracle marks whole original file size lost when its checksum is absent from final snapshot. "Pessimistic Computation of Data Loss" (Algorithm 1; §6.3.1). As of Preprint edition labeled Jan 31 2024. Original study or issuing organization’s own account. A one-bit change counts full-file size; this does not verify application correctness, filename fidelity or confidentiality. ^f2

- Benign installation workload 3 seconds baseline versus 8 seconds with TRACK+OBF. "Time [s]" (Table 7; §6.3.3). As of Preprint edition labeled Jan 31 2024. Original study or issuing organization’s own account. Different mitigation configuration from 5-second DEL+OBF; its utility cannot be inferred from this comparison. ^f3

## Views

- Jan von der Assen and colleagues: Detection should be integrated with mitigation; effectiveness trades off against usability/resource costs. Abstract/design and cross-configuration measurements;5 second recommendation is scoped to tolerable delays. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

GuardFS measures how filesystem interception plus detection reduces ransomware-modified bytes in a short laboratory window. Five-second DEL+OBF yields much less counted loss than no defense, but the whole-file checksum metric is pessimistic and does not establish restored application semantics. The benign overhead example uses TRACK+OBF, a different configuration.

## Key numbers

- Across eight ransomware samples,5-second DEL+OBF mean loss 703 kB versus 7425152 kB no defense. (Table 6; §6.3.1).
- Benign installation workload 3 seconds baseline versus 8 seconds with TRACK+OBF. (Table 7; §6.3.3).

## Methods and limits

FUSE overlay prototype, trained detector, eight-sample reactive mitigation comparison and separate benign-workload measurements. Self-evaluation on small ransomware sample and short window, one experiment/condition. No prolonged adaptive mitigation guarantee, confidentiality endpoint or verified clean-state recovery. UZH and armasuisse CyberMind support stated; no known competing interests declared.
