---
type: "source"
accessed: "2026-10-13"
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix","Industrial compensating controls and exploit-rejection tests"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Control System Applicable Use Assessment of Secure Computing Corporation – Secure Firewall (Sidewinder)"
author: ["Hadley, MD","Clements, SL"]
issued: "2009"
publisher: "Pacific Northwest National Laboratory"
report-number: "PNNL-18295"
link: "https://www.pnnl.gov/main/publications/external/technical_reports/PNNL-18295.pdf"
tier: 1
---

# Sidewinder control-system assessment

**Provenance.** January 2009 PNNL report; read test configuration, results and recommendations.

**Who is behind it.** PNNL/Battelle researchers; prepared for Secure Computing under a DOE related-services agreement. Contributors: TW Edgar, MP Allen, PA Craig. Vendor-sponsored assessment.

## Facts
- The firewall had "28 signatures" for Modbus/TCP, DNP3/TCP and ICCP/TCP (printed p.3). Original 2009 assessment. ^f1
- It "alerted on these protocols when probed with known malicious traffic" (p.8). Same assessment; detection result, without a block-count denominator. ^f2
- Directed-UDP phasor testing added ".00009 and .00017 seconds" latency (p.8), on a noncongested link. Original measurements. ^f3

## Views
- PNNL judged the tool useful and recommended clearer rule views and more industrial support; qualitative, sponsor-linked assessment. ^v1

## Summary
The test shows compatibility and detection on an emulated control-center network. Library inference: low observed latency does not establish performance under attack load or safe behavior during every process state. A signature count also cannot reveal the fraction of vulnerabilities covered. The relevant deployment test would pair known-exploit rejection with required communications and congested-link behavior.

## Key numbers
- Derived latency conversion: 90–170 microseconds (p.8).

## Methods and limits
Lab/replayed feeds; no release timing, CVE-coverage denominator or operating-plant prevention record.
