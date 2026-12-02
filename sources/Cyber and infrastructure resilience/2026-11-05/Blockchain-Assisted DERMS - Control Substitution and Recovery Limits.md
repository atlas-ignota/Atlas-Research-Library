---
type: "source"
kind: "paper"
title: "Blockchain-Assisted Resilient Control for Distributed Energy Resource Management Systems"
author:
  - "Ahmad, Seerin"
  - "Nakka, Kalyan"
  - "Kim, Taesic"
  - "Han, Dongjun"
  - "Won, Dongjun"
  - "Ahn, Bohyun"
issued: 2024
publisher: "IEEE Access"
doi: "10.1109/access.2024.3516581"
link: "http://dx.doi.org/10.1109/ACCESS.2024.3516581"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "Cyber and infrastructure resilience"
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
original: "https://kalyan-nakka.github.io/assets/pdf/2024_IEEE_Access.pdf"
written-by: "gpt-6"
---

# Blockchain-Assisted Resilient Control for Distributed Energy Resource Management Systems

## Provenance
Imported dot draft dot escher 2026-11-05\Blockchain-Assisted DERMS - Control Substitution and Recovery Limits.md; independently sampled original source as described: Title/byline/funding/licence; §§VI and VII; exact named hardware and HLF topology paragraphs; recovery narrative. Printed page footers inspected. Retrieval: https://kalyan-nakka.github.io/assets/pdf/2024_IEEE_Access.pdf.

## Who is behind it
Researchers at Texas A&M University-Kingsville, Texas A&M, University of Missouri and Inha University; funding DoE DE-EE0009026 and NSF CNS-2219733. Byline explicitly DONGJUN HAN; correct bibliographic Dongjn typo.

## Facts
- The HIL testbed uses simulated power equipment with real Pi 4B DERMS/gateway hosts and a Linux blockchain host. Exact excerpt: "implemented in Raspberry Pi 4Bs" (§VI, p.191755 (PDF p.8)). As of 2024-12-12. Original source findings/account. ^f1
- Hyperledger Fabric uses one organization, one orderer, one peer and one channel. Exact excerpt: "one organization that comprises of one Orderer node, one Peer node" (§VI-C, p.191757 (PDF p.10)). As of 2024-12-12. Original source findings/account. ^f2
- The fallback-control narrative reports all DER frequencies returning near nominal. Exact excerpt: "all DERs returning to near-nominal frequencies" (§VII-B, p.191758 (PDF p.11)). As of 2024-12-12. Original source findings/account. ^f3

## Views
- Ahmad and colleagues: The authors recommend blockchain-assisted fallback control to sustain DER operation during central-server outages, based on their testbed responses. (§VII-B and Conclusion). ^v1

## Summary
This IEEE Access study proposes an alternative control path for distributed energy resources when a centralized management server fails or is attacked. A hardware-in-the-loop testbed combines a simulated electrical plant with Raspberry Pi gateways and a DERMS server, while a Linux host runs the blockchain service (§VI, p.191755). Smart contracts provide fallback frequency and voltage control. The Hyperledger Fabric topology uses one organization, one orderer, one peer and one channel (p.191757), so it should not be treated as independently distributed organizational redundancy. In the illustrated interruption scenario, the authors report that fallback control restores near-nominal DER frequencies (p.191758). This establishes a bounded control-substitution demonstration under the testbed assumptions. It does not demonstrate malware removal, trusted host reconstruction or verified failback. The inspected narrative does not give a repeated-trial success rate or a precise measured settling-time distribution, and scheduled activation time is not restoration latency.

## Key numbers
- The HIL testbed uses simulated power equipment with real Pi 4B DERMS/gateway hosts and a Linux blockchain host. (§VI, p.191755 (PDF p.8)).

## Methods and limits
- Title/byline/funding/licence; §§VI and VII; exact named hardware and HLF topology paragraphs; recovery narrative. Printed page footers inspected.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in Blockchain-Assisted DERMS - Control Substitution and Recovery Limits - Full text. IEEE Access 2024 paper, printed pages 191748–191762; all 15 physical PDF pages, including references and author biographies. Obtained from the coauthor’s public site. Tables and waveform/diagram labels are retained in extraction order without interpreting their alignment. Figure captions are available; no graphics are embedded. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-derms
