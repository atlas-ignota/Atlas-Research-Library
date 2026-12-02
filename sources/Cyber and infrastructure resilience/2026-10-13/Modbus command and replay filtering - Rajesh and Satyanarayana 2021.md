---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Detection and Blocking of Replay, False Command, and False Access Injection Commands in SCADA Systems with Modbus Protocol"
author: ["L, Rajesh", "Satyanarayana, Penke"]
issued: 2021-09-27
publisher: "Security and Communication Networks"
link: "http://dx.doi.org/10.1155/2021/8887666"
doi: "10.1155/2021/8887666"
tier: 3
license: "https://creativecommons.org/licenses/by/4.0/"
csl-type: journal-article
oa-url: "https://downloads.hindawi.com/journals/scn/2021/8887666.pdf"
oa-version: "publishedVersion"
---

# Modbus command and replay filtering

**Provenance.** Read original [publisher full text](https://onlinelibrary.wiley.com/doi/10.1155/2021/8887666), especially §§3–4 and Tables 3–4. Bibliography/retraction check pending.

**Who is behind it.** Koneru Lakshmaiah Education Foundation engineering researchers; university support acknowledged, no conflicts declared.

## Facts
- Lab filtering reportedly "blocked 98, 148, and 197 commands" from batches of 100, 150 and 200 (§4). Original 2021 water-tank testbed results. ^f1
- Timing tests report "16 ms average time delay" at 1,000 ms polling (§4.1.2). Same laboratory source. ^f2

## Views
- Authors claim 97% blocking from source/function/register restrictions and sequence/time checks. Aggregation is unclear; Tables 3–4 disagree on permitted commands. ^v1
