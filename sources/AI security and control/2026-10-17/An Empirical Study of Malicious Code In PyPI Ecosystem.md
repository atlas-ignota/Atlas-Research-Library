---
type: "source"
kind: "paper"
title: "An Empirical Study of Malicious Code In PyPI Ecosystem"
author: ["Guo, Wenbo","Xu, Zhengzi","Liu, Chengwei","Huang, Cheng","Fang, Yong","Liu, Yang"]
issued: "2023-09-11"
publisher: "2023 38th IEEE/ACM International Conference on Automated Software Engineering (ASE)"
link: "http://dx.doi.org/10.1109/ASE56229.2023.00135"
doi: "10.1109/ase56229.2023.00135"
arxiv: "2309.11021"
accessed: "2026-10-17"
license: "https://doi.org/10.15223/policy-029"
tier: 1
areas: ["AI security and control"]
topics: ["Abuse reporting and provider response"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# An Empirical Study of Malicious Code In PyPI Ecosystem

**Provenance.** Peer-reviewed ASE study, discovered through response-time literature searches. DOI bibliography verified by bib helper. Read author-hosted open PDF, especially §IV. D–E; author edition is linked below, not assumed identical to publisher layout.

**Who is behind it.** Sichuan University and Nanyang Technological University researchers studying malware behavior and lifecycle. Academic empirical work; known-malware collection conditions the sample.

## Facts

- The lifecycle analysis uses 861 package files with download/metadata records: "861 PyPI registry files from Google Cloud" (§IV. E Study Methodology, PDF p. 9; as of 2023-09-11; original empirical analysis). ^f1

- Residual duration is discovery-to-last-download, not report-to-removal: "the time between malicious registry discovery and the last download of the registry as the residual period." (§IV. E, PDF p. 9; as of 2023-09-11; authors’ operational definition). ^f2

- 622 files had a longer residual than incubation period: "622 malicious packages had a residual period longer than the incubation period" (§IV. E, PDF p. 9; as of 2023-09-11; original empirical analysis). ^f3

- Forty percent had residual periods over two months: "this figure rose to 40% in the residual period" (§IV. E, PDF p. 9; refers to more than 2 months; as of 2023-09-11; original empirical analysis). ^f4

## Views

- The authors argue mirror operators should remove reported malware promptly, reasoning that independent synchronization policies can retain deleted upstream artifacts. They do not claim that PyPI alone can remove every cached copy. ^v1

## Summary

The study collects known malicious artifacts and analyzes attributes, attacks, evasion and lifecycle in the PyPI ecosystem. Its directly relevant lifecycle subset contains 861 files. Upload/first-download dates and public-database discovery dates define an incubation period; the time from discovery to last observed download defines a residual period. 622 of 861, or 72.34%, have a longer residual than incubation. Forty percent exceed two months in the residual phase. Those numbers describe post-discovery consumption of known artifacts.

The authors discuss mirror desynchronization as a persistence mechanism: deleting an artifact from the root repository need not synchronize deletion at every mirror. This is a useful historical comparison to Shai-Hulud’s private-registry tail. It does not measure custodian report handling speed, prove execution of downloaded files, or identify actual infection cessation. Public discovery databases may lag the first private finding; last download is also an observational endpoint. Keep these definitions attached when citing the large residual periods. No table-derived response-time values are used here; the lifecycle findings are in prose.

## Key numbers

861 file lifecycle subset; 622/861=72.34% with residual>incubation; 40% residual>2 months(§IV. E, PDF p. 9).

## Methods and limits

Known-malware sample, external discovery dates and observed downloads. Left/right censoring, reporting lag, mirror coverage and downloads without execution limit interpretation. Open edition: https://lcwj3.github.io/img_cs/pdf/An%20Empirical%20Study%20of%20Malicious%20Code%20In%20PyPI%20Ecosystem.pdf .
