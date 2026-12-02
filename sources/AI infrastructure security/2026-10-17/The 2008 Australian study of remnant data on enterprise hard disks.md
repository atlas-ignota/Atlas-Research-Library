---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "The 2008 Australian study of remnant data contained on 2nd hand hard disks: the saga continues"
author: ["Valli, Craig","Woodward, Andrew"]
issued: 2008
publisher: "6th Australian Digital Forensics Conference"
link: "http://ro.ecu.edu.au/adf/58"
doi: "10.4225/75/57B27F6840CC7"
arxiv: "1207.6025"
tier: 2
---

# The 2008 Australian study of remnant data on enterprise hard disks

**Provenance.** Original four-page conference work, read from its arXiv copy. DOI helper confirms 2008 conference publication; arXiv helper's 2012-07-25 date is the later deposit, not the study year. The PDF states: "Any other usage is prohibited without the express permission of the authors" (Copyright, p.4). No library full text made despite a conflicting arXiv licence indication.

**Who is behind it.** Valli and Woodward, Edith Cowan University security researchers. Explicit sampling bias toward enterprise SCSI equipment. No study funder stated in the paper. The authors advocate stronger Australian disposal requirements.

## Facts

- The sample comprised "48 cases", some holding RAID configurations (Introduction, p.1). Original 2008 study; not forty-eight drives. Purchases came through national online auctions and Perth auctions. ^f1
- Four 72GB SCSI drives from a mining company yielded SCADA software, historian data and credentials (cases 2008020–023-AU, p.2). The drives were "all unformatted". Original actual recovery by researchers; no subsequent attack established. ^f2
- A chemical-company RAID held recent files: dates were "less than 3 weeks old" (case 2008004-AU, p.2). Original content-timestamp observation; this does not measure three weeks since disposal. ^f3
- A server advertised as unable to boot yielded superannuation-board administrative credentials and configuration information after analysis (case 2008013-AU, p.2): "administrator passwords". Original recovery; server failure did not establish destruction of its drives' information. ^f4

## Views

- The authors argue process-control information could facilitate severe attacks and propose legislation or centralized sanitization. These are threat assessments, not observed environmental harm or a verified attack originating with the bought disks (Possible causes/Conclusion, pp.3–4). ^v1

## Summary

The paper focuses on enterprise storage and supplies concrete case narratives. Whole control-system configurations, banking-network support documents and nursing-home records were recovered with boot attempts and ordinary forensic tools. This is stronger evidence of usable remnants than merely finding an incomplete erasure log. It is weaker evidence about population prevalence: the study gives cases with multiple drives and deliberately selects enterprise equipment, without a clean aggregate recovery denominator.

## Key numbers

- Forty-eight cases, not forty-eight drives.
- Four mining SCADA drives; two superannuation-server drives; chemical RAID content under three weeks old (pp.1–2).

## Methods and limits

Boot tests, imaging, unformat/undelete equivalents, hex inspection, Scalpel and Autopsy. No complete disposal histories, rate of outsider purchases across the market, or measured downstream misuse. The suggested theft/disgruntled-employee disposal pathway remains speculation.
