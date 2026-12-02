---
type: "source"
kind: "paper"
title: "SANAI: Secure ECC Distributed Keyed Parity Embedded in Weights for Protecting Neural Networks against Bit-Flip Attacks"
author: ["Rahaman, Habibur","Lobo, Daniel","Ferdous, Md Rezoan","Bhunia, Swarup"]
issued: "2026-11-01"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.02042"
arxiv: "2611.02042"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SANAI: Secure ECC Distributed Keyed Parity Embedded in Weights for Protecting Neural Networks against Bit-Flip Attacks

**Provenance.** Imported from dot escher 2026-11-04/SANAI - Clean-Carrier Assumptions and Ungated Integrity Alerts.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.02042v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "carriers stay clean" (§7 Discussion and Limitations). The headline localized-fault model leaves parity carriers clean; uniform corruption also attacks those layers. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "the flag is advisory and never gates the datapath." (§6 hardware evaluation). Software performs recovery. Area numbers are synthesis estimates, distinct from deployed prevention measurements. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Synthesis and RTL/software tests do not establish deployed end-to-end resistance to arbitrary tampering. ^v1

## Summary

SANAI embeds keyed distributed parity in neural-network weights to detect and repair corruption. The paper's principal localized-fault curves assume parity-carrying layers stay clean; a separate uniform corruption model also damages those carriers and performs worse. Hardware checking is designed to be lightweight, but its alert flag is advisory and never gates computation; recovery is performed by software. Thus an integrity alert, correction and preventing corrupted inference are different endpoints. The trusted checker and seed, code capacity and attacker knowledge bound protection. Synthesis and RTL/software tests do not establish deployed end-to-end resistance to arbitrary tampering.

## Methods and limits

Selected primary text checked; no independent replication or operational validation.
