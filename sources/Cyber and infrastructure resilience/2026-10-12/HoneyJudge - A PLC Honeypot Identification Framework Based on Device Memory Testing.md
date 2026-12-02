---
type: source
kind: paper
title: "HoneyJudge: A PLC Honeypot Identification Framework Based on Device Memory Testing"
author: ["Zhu, Hengye","Liu, Mengxiang","Chen, Binbin","Che, Xin","Cheng, Peng","Deng, Ruilong"]
issued: 2024
publisher: "IEEE Transactions on Information Forensics and Security"
link: "http://dx.doi.org/10.1109/TIFS.2024.3407520"
doi: "10.1109/tifs.2024.3407520"
license: "https://ieeexplore.ieee.org/Xplorehelp/downloads/license-information/IEEE.html"
accessed: 2026-10-12
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS honeypot realism and detection"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# HoneyJudge: A PLC Honeypot Identification Framework Based on Device Memory Testing

**Provenance.** Traced from ICSLure's comparison. Parallel reader read the complete [author-uploaded manuscript](https://www.researchgate.net/publication/381022075_HoneyJudge_A_PLC_Honeypot_Identification_Framework_Based_on_Device_Memory_Testing); locations below are manuscript pages. IEEE endpoint required JavaScript. Bibliography verified by bib on 2026-10-12 (IEEE TIFS 2024; vol. 19, pp. 6028–6043 per Semantic Scholar). On 2026-10-12 the full-text pass found no open copy: the DOI and IEEE Xplore PDF returned a sign-in page, ResearchGate returned HTTP 403, Wayback held no capture of either, and Unpaywall, Semantic Scholar and OpenAlex list the article as closed (no White Rose deposit, no PDF on the authors' pages); full text unavailable, so the note is lowered to tier 2. f1 was checked against the publisher abstract (via Semantic Scholar) and matches ("six representative memory features"; system-, user- and process-level categories); f2 and v1 could not be checked against the text.

**Who is behind it.** Zhejiang, Sheffield and Singapore University of Technology and Design researchers. Chinese public/university, Xiaomi Foundation and Singapore NRF support disclosed; authors evaluate their own detector.

## Facts

- Detector extracts "six representative memory features" (Abstract; §§III–IV): system, user and process features. As of 2024; original method. ^f1
- Table III reports "100% detection" across five empirical decoys, including a taskless S7-300 (§V-B, manuscript p.9). Same date; original laboratory benchmark. ^f2

## Views

- Authors identify persistent memory-emulation gaps and acknowledge that "some features require manual analysis and extraction" (§VI, manuscript p.14). Generalization beyond their references remains limited. ^v1

## Summary

Memory probes and process interventions test semantics, logic execution, noise and dynamic responses. Weighted voting combines evidence.

**Library assessment:** genuine PLC hardware does not guarantee a convincing decoy process. The idling device passes several system/control checks but lacks expected process behavior. This also resolves a misleading reading of ICSLure: the older study's TIA Portal acceptance of an idling PLC is weaker than acceptance by its complete detector. Replaying noise or adding an LSTM is not sufficient if intervention responses violate a process reference. Tests needing historical reference data and manual expertise may be harder for an unfamiliar attacker to apply.

## Key numbers

- Five empirical targets; 288 system-memory collections (§V).
- LSTM process residual 3.56 versus threshold 3 (Table XI; §V-C).

## Methods and limits

Known laboratory configurations; five further designs assessed qualitatively. No broad false-positive estimate, held-out site, blinded adversary cohort or AI-traffic classification.
