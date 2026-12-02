---
type: "source"
kind: "paper"
title: "RADAR: Run-time Adversarial Weight Attack Detection and Accuracy Recovery"
author: ["Li, Jingtao","Rakin, Adnan Siraj","He, Zhezhi","Fan, Deliang","Chakrabarti, Chaitali"]
issued: "2021-02-01"
publisher: "2021 Design, Automation & Test in Europe Conference & Exhibition (DATE)"
arxiv: "2101.08254v1"
doi: "10.23919/date51398.2021.9474113"
link: "http://dx.doi.org/10.23919/DATE51398.2021.9474113"
accessed: 2026-11-06
bib: "verified"
retracted: false
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# RADAR: Run-time Adversarial Weight Attack Detection and Accuracy Recovery

**Provenance.** Imported from dot escher 2026-11-04/RADAR - Partial Accuracy Recovery and Configuration Costs.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/pdf/2101.08254). Identifier metadata verified with the prescribed bib helper (10.23919/DATE51398.2021.9474113). Read edition is arXiv v1 dated January 20, 2021; the DOI record dates the proceedings February 1, 2021.

**Who is behind it.** Arizona State and Shanghai Jiao Tong researchers evaluate their proposed detection/recovery method. The read edition is arXiv v1; hardware timing is simulated rather than measured in a deployed system.

## Facts

- Table III reports ResNet18 accuracy of 60.69% after recovery from ten bit corruptions with group size 512 and interleaving, compared with corrupted accuracy 0.18% and clean accuracy 69.79% (PDF p.5; column "with interleave"). The rendered row/column alignment was checked. Original 2021 experiment; accuracy recovery remains below clean performance. ^f1
- The authors state "The time overhead with interleaving is shown in brackets" (§VII-A, PDF p.5). Visually checked Table IV gives 1.83% ResNet18 and 5.27% ResNet20 with interleaving; 0.58% ResNet18 excludes it. Original gem5 timing simulation with eight Cortex-M4F cores at 1 GHz, arXiv v1 January 20, 2021. ^f2

## Views

The authors present RADAR as a low-overhead defense with accuracy recovery under the tested bit-corruption model. The checked results show partial, configuration-dependent recovery. ^v1

## Summary

RADAR detects certain adversarial weight corruptions and recovers some model accuracy without reconstructing the original weights. Its recovery result depends on model, corruption count, grouping and interleaving. The checked ResNet18 example improves dramatically from the corrupted baseline, but remains below clean accuracy. Cost also depends on configuration: the smallest timing headline omits interleaving, while the corresponding interleaved setup has higher simulated overhead. Those timings come from gem5 rather than a deployed hardware measurement. The threat model protects reference storage and system kernels, so results should not be applied to an attacker with unrestricted control of the serving system. The paper is useful for separating detection, partial functional recovery and original-weight integrity. It does not supply a production detection-delay distribution, universal coverage of weight changes or a guarantee against adaptive attacks. The journal/conference DOI record and the explicitly read preprint version are recorded together.

Importer assessment: partial accuracy restoration is not restoration of original weights. Coverage is restricted by the tested bit-corruption model, and gem5 timing is not deployed-hardware measurement. A sub-1% headline must retain its configuration. No production detection-delay distribution is established.

## Key numbers

- ResNet18 clean/corrupted/recovered accuracy: 69.79%/0.18%/60.69% (Table III); interleaved overhead 1.83% and 5.27% for the two models (Table IV).

## Methods and limits

Read abstract, threat assumptions, recovery and timing discussion; visually inspected rendered Tables III and IV. No artifact reproduction.

## Full-text handling

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added RADAR - Partial Accuracy Recovery and Configuration Costs - Full text from arXiv:2101.08254v1, 20 January 2021; preprint of the linked DATE 2021 work. The conversion represents all 6 physical PDF pages, retains figure captions, and records extraction limitations. Tables III–IV (PDF p. 5) were checked against rendered pages. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-radar
