---
type: "source"
kind: "paper"
title: "Hardware Security Implications of Reliability, Remanence, and Recovery in Embedded Memory"
author:
  - "Skorobogatov, Sergei"
issued: "2018-10-11"
publisher: "Journal of Hardware and Systems Security"
doi: "10.1007/s41635-018-0050-5"
link: "http://dx.doi.org/10.1007/s41635-018-0050-5"
license: "https://creativecommons.org/licenses/by/4.0"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://link.springer.com/article/10.1007/s41635-018-0050-5"
written-by: "gpt-6"
---

# Hardware Security Implications of Reliability, Remanence, and Recovery in Embedded Memory

## Provenance
Imported dot draft dot escher 2026-11-05\Embedded Memory Remanence - Erase Before Unlock and Sample Limits.md; independently sampled original source as described: Springer body through Jina §§4.1 and5; matching published PDF identity and licence. No figure measurements independently made. Retrieval: https://r.jina.ai/https://link.springer.com/article/10.1007/s41635-018-0050-5; alternate https://d-nb.info/1171779186/34.

## Who is behind it
Sergei Skorobogatov, Department of Computer Science and Technology, University of Cambridge. Original physical-device experiments, older embedded microcontrollers.

## Facts
- Tested power glitching circumvents erase-before-unlock behavior in PIC16F873, ATmega 163 and ATtiny 12; the conclusion warns stored content can remain when protection is disabled. Exact excerpt: "leaving the on-chip memory contents intact" (§5 Conclusions; tested devices in §4.1). As of 2018-10-11. Original source findings/account. ^f1
- The SRAM comparison covers nine samples across three Motorola device/batch groups. Exact excerpt: "nine different samples" (§4.1 Data Remanence Results, Fig.3 discussion). As of 2018-10-11. Original source findings/account. ^f2
- Temperature remanence time is measured at the point where 50% of cells lose their state. Exact excerpt: "50% of cells lost their state" (§4.1 Data Remanence Results, temperature paragraph). As of 2018-10-11. Original source findings/account. ^f3

## Views
- Sergei Skorobogatov: Secure-system designers should test varied samples under varied conditions because remanence varies substantially within and across device groups. (§5 Conclusion). ^v1

## Summary
Skorobogatov investigates security consequences of memory remanence and retention in embedded microcontrollers. The experiments connect two distinct problems: volatile SRAM can retain recoverable state after power loss, while nonvolatile erase sequencing can clear protection before stored data are destroyed. The SRAM comparison includes nine samples across three Motorola device or batch groups and finds substantial within-group variation (§4.1). Temperature-related remanence time is defined by the point at which half the cells lose state, rather than by successful recovery of a cryptographic key. Separate physical power manipulation targets intended erase-before-unlock behavior in several older Flash/EEPROM microcontrollers. The conclusion warns that protection can be disabled while memory contents remain intact, and recommends testing varied samples and conditions (§5). These results support caution about treating an erase command or administrative protection state as proof of destruction. They do not establish modern GPU extraction, cloud-copy retirement or population-wide failure rates.

## Key numbers
- Tested power glitching circumvents erase-before-unlock behavior in PIC16F873, ATmega 163 and ATtiny 12; the conclusion warns stored content can remain when protection is disabled. (§5 Conclusions; tested devices in §4.1).
- Temperature remanence time is measured at the point where 50% of cells lose their state. (§4.1 Data Remanence Results, temperature paragraph).

## Methods and limits
- Springer body through Jina §§4.1 and5; matching published PDF identity and licence. No figure measurements independently made.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in Embedded Memory Remanence - Erase Before Unlock and Sample Limits - Full text. 2018 Journal of Hardware and Systems Security paper, publisher PDF preserved by the German National Library; eight physical PDF pages. No numeric printed page footers were available in the extraction. Figure captions are retained; graphics are omitted. This is the 2018 paper, not a modern-device replication. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-memory
