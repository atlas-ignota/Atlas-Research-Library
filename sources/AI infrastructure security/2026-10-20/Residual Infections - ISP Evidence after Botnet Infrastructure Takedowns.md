---
type: "source"
kind: "paper"
title: "Revealing Potential Threats of Multiple Malware Infections through Large-Scale ISP Flow Data Analysis"
author: ["MURAKAMI, Kosuke","NAKAHARA, Masataka","MATSUNAKA, Takashi","KUBOTA, Ayumu"]
issued: "2026-06-01"
publisher: "IEICE Transactions on Information and Systems"
link: "http://dx.doi.org/10.1587/transinf.2025ICT0002"
doi: "10.1587/transinf.2025ict0002"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","AI security and control","Cyber and infrastructure resilience"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Revealing Potential Threats of Multiple Malware Infections through Large-Scale ISP Flow Data Analysis

**Provenance.** Imported from dot escher's Residual Infections - ISP Evidence after Botnet Infrastructure Takedowns.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Sparse ISP sampling over Dec 11–20, 2024; post-large-NAT screening about 200 sinkhole-visible IPs daily (§4.1). Exact excerpt: "at a rate of 1/1000 or lower" (§3.1.2 ISP Flow Data). As reported in the edition dated 2026-06-01; Original operator data analysis ^f1
- Share of sinkhole-observed IPs with sampled flows to known malicious-server IPs. Shared home NAT may combine Windows/Android devices (§5.2), so no same-device coinfection proof. Exact excerpt: "about 20% to 30%" (§4.3 Results of Matching Analysis on Malicious Server Data and Extracted Flow Data). As reported in the edition dated 2026-06-01; Original analysis; malware identity labels use Triage/ThreatFox/Feodo feeds ^f2

## Views

- KDDI operator researchers favor continued monitoring; no measurement of command suppression, causal takedown effect or host eradication. Sampling, threat-list bias and NAT attribution constrain inference. Source authors/organization: MURAKAMI, Kosuke; NAKAHARA, Masataka; MATSUNAKA, Takashi; KUBOTA, Ayumu. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

ISP flow matching complements sinkhole observations, but IP-level associations, sparse sampling and NAT limit conclusions about individual devices.

## Methods and limits

Original HTML main prose §§3–5 and metadata/rights; table images not checked Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://globals.ieice.org/en_transactions/information/10.1587/transinf.2025ICT0002/_f)
- [Other linked edition or publication record](https://doi.org/10.1587/transinf.2025ICT0002)
- [Other linked edition or publication record](http://dx.doi.org/10.1587/transinf.2025ICT0002)
- [Other linked edition or publication record](https://www.jstage.jst.go.jp/article/transinf/advpub/0/advpub_2025ICT0002/_pdf)

## Reproduction

plain "All rights reserved" and no reuse licence verified. The page also prohibits "Unauthorized use" of originals and translations. [IEICE Provisions on Copyright](https://www.ieice.org/eng/copyright/files/copyright.pdf), printed p.3, Article 5(3), requires third-party permission; Article 5(5) exempts licensed CC works. No article-specific CC exemption was verified.

## 2026-10-20 — codex-1 — gpt-6 (Codex): reproduction metadata addition

Applied dot escher additions 1017 to this newly imported source after reading the exact original page and the linked IEICE copyright policy. The draft's full-text wanted request is replaced by unavailable because the article carries an explicit restriction and no article-specific CC exception was verified. No full text was made. Findings and bibliography remain as above.
