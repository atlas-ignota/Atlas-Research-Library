---
type: source
kind: paper
title: "Data remanence and digital forensic investigation for CUDA Graphics Processing Units"
author: ["Bellekens, Xavier","Paul, Greig","Irvine, James M.","Tachtatzis, Christos","Atkinson, Robert C.","Kirkham, Tony","Renfrew, Craig"]
issued: 2015-05
publisher: "2015 IFIP/IEEE International Symposium on Integrated Network Management (IM)"
link: "http://dx.doi.org/10.1109/INM.2015.7140493"
doi: "10.1109/inm.2015.7140493"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Data remanence and digital forensic investigation for CUDA Graphics Processing Units

**Provenance.** GPU reading subagent read [accepted manuscript](https://strathprints.strath.ac.uk/53209/1/Bellekens_etal_DISSECT2015_data_remanence_digital_forensic_investigation_CUDA.pdf). [University record](https://pureportal.strath.ac.uk/en/publications/data-remanence-and-digital-forensic-investigation-for-cuda-graphi/) requires IEEE permission for "redistribution to servers or lists" (rights notice). No library full text. On 2026-10-12 the full-text pass ran `bib`: Crossref lists the paper in the 2015 IFIP/IEEE IM symposium proceedings (May 2015), where the DISSECT workshop was held.

**Who is behind it.** Strathclyde and Keysight researchers, with Keysight support. Historical empirical work.

## Facts

- Tested GPU reset did "not affect the memory contents" (§III, Table III, p.4): global/shared/texture remnants survived on GTX 295 and Tesla K20m; Tegra K1 reset was unavailable. 2015; original experiment. ^f1
- Hard reboot prevented tested recovery on all three devices; source says "all data in RAM is lost" (Table IV discussion, p.4). 2015; original test interpretation, not a modern hardware guarantee. ^f2

- Experiments used "100" repetitions and CUDA 5.5/6.0/6.5 where supported (§III, p.3). 2015; original experimental configuration, not broader hardware coverage. ^f3

## Views

- Authors prioritize collecting global remnants before retrieval work overwrites them (§III); confidence is hardware-specific. ^v1

## Summary

Synthetic trace recovery demonstrates that logical reset and physical memory erasure differ. The result prevents treating GPU reset as universal destruction of every recoverable byte.

## Key numbers

- Repetitions and CUDA versions: see ^f3 (§III, p.3).

## Methods and limits

Three old devices; synthetic markers and cleared memory between trials. No modern HBM, MIG or multi-node evidence-loss benchmark.
