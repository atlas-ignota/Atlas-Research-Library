---
type: source
kind: report
title: "The Financial Services Sector’s Adoption of Cloud Services"
author: ["U.S. Department of the Treasury"]
issued: 2023-02-08
publisher: "U.S. Department of the Treasury"
link: "https://home.treasury.gov/system/files/136/Treasury-Cloud-Report.pdf"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Financial Services Sector’s Adoption of Cloud Services

**Provenance.** Treasury/FBIIC report; relevant adoption, resilience and concentration sections and interview annex read. Date verified by [Treasury's release](https://home.treasury.gov/news/press-releases/jy1252).

**Who is behind it.** Financial-sector risk agency; interviews include banks, cloud vendors and other stakeholders. Operational accounts are mostly unattributed.

## Facts

- Treasury names "AWS, GCP, and Microsoft Azure" as the three major CSPs (§6.4, p. 57; February 2023; original synthesis). ^f1
- Most practical exit plans run on "months to years" (§6.3, p. 56; February 2023; original interview finding). ^f2
- One institution could not confidently validate simultaneous customer recovery in a "second, separate CSP region" (§6.3, p. 54; February 2023; original interview account). ^f3

## Views

- Treasury judges seamless substitution of complex services across CSPs generally impractical; service differences, IAM interoperability and staffing constrain it (§6.3, p. 56). Qualitative assessment. ^v1

## Summary

Different-provider contracts can support different workloads without duplicating any one service. Only a handful of interviewees considered replicating complex IaaS use cases across vendors (§3.5.2). Multiple regions can improve continuity within one provider, but region-level reservations require testing under concurrent demand. Smaller institutions may lack the scale or intermediary options to use geographic redundancy. Treasury identifies incomplete aggregate concentration data, so this report cannot quantify independently surviving replacement capacity.

## Key numbers

- Three major CSPs (Fact 1); exit times are interview estimates, not measured migration distributions.

## Methods and limits

Stakeholder interviews and literature synthesis; no representative standby-capacity census.
