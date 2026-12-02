---
type: source
kind: standard
title: "IEEE Standard for SCADA and Automation Systems"
author: ["Institute of Electrical and Electronics Engineers"]
issued: 2008-05-08
publisher: "IEEE"
link: "https://doi.org/10.1109/IEEESTD.2008.4518930"
doi: "10.1109/ieeestd.2008.4518930"
report-number: "IEEE Std C37.1-2007"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# IEEE Standard for SCADA and Automation Systems

**Provenance.** Read Annex D.3.1–D.5, printed pp.102–105 (PDF114–117), in the [university-hosted original](https://tic.uis.edu.co/ava/pluginfile.php/90807/mod_resource/content/1/C37.1-2007%20IEEE%20Standard%20for%20Scada%20and%20Automation%20Systems.pdf). Bib verified title/DOI; date supplied by [IEEE's record](https://standards.ieee.org/ieee/C37.1/4292/). No full text: copy states "Authorized licensed use limited to" the named university.

**Who is behind it.** IEEE consensus engineering standard; informative annex, not a mandatory cyber-control requirement. Now inactive-reserved per IEEE.

## Facts

- D.4.1 interrupts "power from all IED outputs"; D.4.2 cuts individual apparatus outputs (p.102). Original design examples, May 2008. ^f1
- D.4.3 cuts interposing-relay coil power, potentially also disabling protection unless outputs are separated (p.103): "disabled for all operations". Original engineering caveat, same date. ^f2
- D.4.4–5 use IED logic/software; failure may be "not be visible or apparent" to operators (pp.104–105). Original caveat, same date. ^f3

## Views

- IEEE prioritizes personnel safety/tagging and leaves scheme selection to designers (D.3.1,D.5). ^v1

## Summary

Five arrangements distinguish physical command interruption from software refusal.

## Key numbers

- Five examples; no latency, quantified cost or cyber test.

## Methods and limits

Historical design guidance, not current deployment evidence. Summary shortened to respect source reproduction limits.
