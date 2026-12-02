---
type: "source"
kind: "paper"
title: "Understanding the Robustness of SSDs under Power Fault"
author: ["Zheng, Mai","Tucek, Joseph","Qin, Feng","Lillibridge, Mark"]
issued: "2013"
publisher: "USENIX Association, 11th USENIX Conference on File and Storage Technologies"
link: "https://www.usenix.org/conference/fast13/technical-sessions/presentation/zheng"
original: "https://www.usenix.org/system/files/conference/fast13/fast13-final80.pdf"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Understanding the Robustness of SSDs under Power Fault

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Understanding the Robustness of SSDs under Power Fault.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.usenix.org/system/files/conference/fast13/fast13-final80.pdf); this is a source reading, without experimental replication.

## Who is behind it

Ohio State/HP Labs authors evaluate their framework; vendors blinded (§4.1, p.278). Partial NSF funding: CCF-0953759, CCF-1218358 (§8, p.283).

## Facts

- The historical test sample contains fifteen SSDs, ten models and five vendors. Exact excerpt: "ﬁfteen representative SSDs (ten different models) from ﬁve different vendors" (section 4.1 Block Devices, printed p.278). As of 2013. Original device experiment. ^f1
- The authors detect unserializable writes in eight of the tested SSDs; serialization errors imply at least one dropped or misordered write. Exact excerpt: "unserializable writes in eight tested SSDs" (section 5.4, printed p.280). As of 2013. Original device experiment. ^f2

- Thirteen of fifteen tested SSD devices show failure behavior contrary to the authors' expectations over more than three thousand physical power-fault cycles. This historical, selected device sample does not establish modern SSD failure prevalence. Exact excerpt: "13 out of the 15" (§1, Introduction; sample and power-fault methodology in §§3-4). As of 2013. Original author evaluation; not independently replicated here. ^f3

## Views

- The authors recommend power-fault testing actual SSD models rather than assuming block-device durability behavior. ^v1

## Summary

The researchers cut power to real storage devices using separate hardware and examine which writes survive. Their SSD sample spans fifteen devices, ten models and five vendors, exposed to more than three thousand power-fault cycles. Thirteen devices show failure behavior contrary to expectations, and eight exhibit unserializable writes. Observations include corruption, partial writes and severe device failures. The experiment distinguishes physical power interruption from software-emulated failure and supplies direct evidence that storage behavior can violate application assumptions. However, devices are historical and anonymized, workloads are intentionally stressful, and internal firmware explanations remain hypotheses. The results do not establish current SSD fleet prevalence or guarantee every possible fault is detected.

## Methods and limits

PDF byline, abstract/introduction, section 4.1 sample and section 5.4 serialization findings.

Prose checked, flattened tables avoided. Erratum retained as lead but not independently fetched in this subtask. No modern-device tests or replication.

## Import checks and corrections

- Do not claim this verification pass read the erratum.

**Full-text handling.** Tier 2; no restrictive notice observed in extracted publisher PDF.

## Source and versions

- Publisher erratum (lead only; not read this run): https://www.usenix.org/system/files/conference/fast13/fast13_errata_slip.pdf

- https://www.usenix.org/system/files/conference/fast13/fast13-final80.pdf
