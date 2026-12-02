---
type: "source"
kind: "report"
title: "Apache Log4j Vulnerabilities (Log4Shell, CVE-2021-44228, CVE-2021-45046) - Impact to Siemens Products"
author: ["Siemens ProductCERT"]
issued: "2021-12-13"
publisher: "Siemens"
link: "https://productcert.siemens.com/productcert/html/ssa-661247.html"
report-number: "SSA-661247"
accessed: "2026-10-17"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Apache Log4j Vulnerabilities (Log4Shell, CVE-2021-44228, CVE-2021-45046) - Impact to Siemens Products

**Provenance.** Read the vendor advisory summary, affected-product rows, HES UDIS description, vulnerability classification and revision history. Examined version 3.0, updated 9 August 2022; HES UDIS fix information was added 10 May 2022. Found through metering-head-end vulnerability searches.

**Who is behind it.** Siemens ProductCERT reports and remediates its own products. Primary vendor acknowledgement and fix status, not independent customer deployment verification.

## Facts

- The affected-product table lists HES UDIS, defined as Head-End System Universal Device Integration System, and reports: “Specific fix versions based on V6.0.2 and V6.0.3 were released and deployed for all affected projects” (HES UDIS row). As of advisory v3.0, 9 August 2022; original vendor report. Row alignment was checked in the HTML table. ^f1
- The advisory describes Log4j remote-code-execution vulnerabilities and includes “HES UDIS” among affected products (Summary; Vulnerability Classification; Product Description). As of that version; original vulnerability disclosure. No meter service switch operation, customer exploit, deployed meter count or outage is established. ^f2

## Views

- Siemens recommends applying the listed product-specific fixes and defense-in-depth measures. Its project-wide deployment claim is vendor-reported, with no independent customer audit provided. ^v1
