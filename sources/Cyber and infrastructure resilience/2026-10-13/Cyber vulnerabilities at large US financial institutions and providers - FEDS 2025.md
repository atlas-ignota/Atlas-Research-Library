---
type: source
kind: paper
title: "Cyber Vulnerabilities at Large US Financial Institutions and Their Third-Party Service Providers"
author: ["Chang, Jin-Wook", "Dice, Jacob", "Du, Shengwu", "Flury, Adam", "Jerow, Sam", "Lee, Seung Jung", "Schreft, Stacey", "Vandre, Craig"]
issued: 2025-11
publisher: "Finance and Economics Discussion Series"
link: "http://dx.doi.org/10.17016/FEDS.2025.103"
doi: "10.17016/feds.2025.103"
report-number: "FEDS 2025-103"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Shared infrastructure suppliers and fallback capacity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "http://www.usa.gov/publicdomain/label/1.0/"
csl-type: journal-article
oa-url: "https://www.federalreserve.gov/econres/feds/files/2025103pap.pdf"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Cyber Vulnerabilities at Large US Financial Institutions and Their Third-Party Service Providers

**Provenance.** [Original working-paper PDF](https://www.federalreserve.gov/econres/feds/files/2025103pap.pdf); title, methods and provider-analysis sections read. DOI metadata/retraction check await bib.

**Who is behind it.** Federal Reserve Board/Kansas City Fed and University of Maryland researchers. Authors' views, not Board policy; proprietary CyberCube model/data.

## Facts

- Microsoft Exchange Online, AWS, DigiCert, CloudFlare and Microsoft Azure are each connected to "95 or more" of the top 100 banks and top 100 NBFIs (§4.3, p. 14; connection data December 2024; original analysis of commercial data). ^f1
- The paper explicitly says "we do not observe" institutions' actual risk management and operational resilience (§3, p. 9; November 2025; original methods limitation). ^f2

## Views

- Authors identify third-party concentration as a financial vulnerability, based on shared connections and simulated losses; their modeled SPoF category indicates possible shared losses, not demonstrated sole dependence (§§3–4). ^v1

## Summary

This supplies a named, high-coverage dependency observation, especially for certificates, network services and enterprise cloud/software. Connections neither identify the supported essential function nor show that its failure stops the firm. Security/exposure scores are external proxies. Scenarios exclude some financial spillovers and reveal no installed replacement-capacity inventory. Geographic presence is likewise not a workload or standby-capacity allocation.

## Key numbers

- 100 banks plus 100 NBFIs; each named service connects to at least 95 in each sample (§4.3/Fact 1).

## Methods and limits

Commercial technographic data and simulation; actual resilience unobserved. Core scoring data September 2025 differs from connection-data vintage.
