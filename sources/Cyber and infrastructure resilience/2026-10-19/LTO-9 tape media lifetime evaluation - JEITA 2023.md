---
type: "source"
accessed: "2026-10-19"
areas: ["Cyber and infrastructure resilience"]
topics: ["Long-term digital preservation and integrity checking"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "LTO-9テープメディアの寿命評価 [Lifetime evaluation of LTO-9 tape media]"
author: ["Japan Electronics and Information Technology Industries Association, Tape Storage Technical Committee"]
issued: "2023"
publisher: "JEITA"
link: "https://home.jeita.or.jp/standardization/committee/pdf/tape-lifespan_202312.pdf"
report-number: "Revision 1, December 2023"
tier: 2
---

# LTO-9テープメディアの寿命評価 [Lifetime evaluation of LTO-9 tape media]

**Provenance.** Original nine-page Japanese technical evaluation, December 2023 Revision 1; entire helper text read. Found by following Fujifilm's50-year claim to JEITA's own committee repository. English descriptions below are this worker's translations; exact quotes retain Japanese/source notation.

**Who is behind it.** JEITA's Tape Storage Technical Committee, an industry group whose current membership includes Sony, IBM Japan, NEC, Fujifilm and Unitex. This is primary industry testing, not independent public-laboratory replication.

## Facts

- This LTO-9 study measured read-signal decay, relying on LTO-7's similar BaFe composition for saturation-magnetization stability (Overview p. 2: "②再⽣信号の減衰率のみを実施した"). Original2023 study scope, narrower than a repeated complete-cartridge ageing programme. ^f1
- Signal decay was about "0.04 dB/decade", meaning per tenfold increase in elapsed time; the extrapolation is approximately 0.4dB after 50 years (p. 8). Original projection, not fifty years observed. ^f2
- The conclusion applies to magnetic performance at "保管環境（25℃）" (p. 9), translating to storage at 25°C. It projects more than 50 years; it does not test future drive/OS/software availability. ^f3

## Views

- The committee recommends a roughly ten-year single-format storage horizon and migration for longer retention because of system support and OS/software compatibility (Considerations p. 9). That operational advice is separate from its magnetic-retention projection. ^v1

## Summary

JEITA's recent LTO-specific source prevents transfer of legacy-audio or IBM 3590 estimates to modern cartridges. It uses time-dependent read-signal decay and cited Fujifilm work connecting attenuation to read quality. Saturation-magnetization evidence is inherited from earlier LTO-7 testing. The 50-year conclusion is a model-based magnetic-performance claim; sample count, confidence interval and a complete mechanical/binder ageing protocol are not supplied here. Migration remains recommended.

## Key numbers

- About 0.04dB per factor-ten elapsed time; about 0.4dB at 50 years (p. 8; f2).
- 25°C projection condition (p. 9; f3).

## Methods and limits

- Industry-authored, partial measurement with extrapolation and cited prior work.
- Cited 2012/2013 Fujifilm technical papers were not read; no raw dataset retained.
- Full text unavailable: plain "All rights reserved" and no reuse licence on the hosting committee website. PDF footer permits attributed quotation and disclaims third-party-figure reuse, rather than granting a general redistribution licence.

## Versions and related records

[Committee repository](https://home.jeita.or.jp/standardization/committee/tape_storage.html) links older LTO-7 and LTO-5 studies. The 2026 drive/media compatibility chart was inspected as a lead; row-specific conclusions are not imported from flattened extraction.
