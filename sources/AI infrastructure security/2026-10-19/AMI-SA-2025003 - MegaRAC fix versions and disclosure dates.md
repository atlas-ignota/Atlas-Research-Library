---
type: source
kind: report
title: "AMI Security Advisory: Security Audit Reported Vulnerabilities (AMI-SA-2025003)"
author: ["AMI"]
issued: 2025-03-11
publisher: "AMI"
link: "https://go.ami.com/hubfs/Security%20Advisories/2025/AMI-SA-2025003.pdf"
report-number: "AMI-SA-2025003"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AMI Security Advisory: Security Audit Reported Vulnerabilities (AMI-SA-2025003)

**Provenance.** Original one-page vendor advisory, reached from Eclypsium. Current revision is dated March 13, 2025; change history preserves the March 11 first publication. Read both normal and layout-preserving PDF extraction; layout confirmed the CVE/fix row association. The PDF metadata/search title incorrectly says AMI-SA-2024002; the document itself says AMI-SA-2025003.

**Who is behind it.** AMI supplies MegaRAC to server OEMs and is the authority for its upstream fix branches. This is a vendor disclosure, not independent verification of patch deployment. No external funding is stated.

## Facts

- The change history dates first publication "03-11-2025" and revision 2 "03-13-2025" (PDF p.1, Change History). As of March 13, 2025; original vendor document history. The revision removed another CVE, rather than documenting customer rollout. ^f1

- For CVE-2024-54085, Fix Version lists "SPx_12.7+" and "SPx_13.5" (PDF p.1, Security Vulnerabilities and Remediation Information). As of March 13, 2025; original upstream fixed-version claim; layout checked against the CVE-2024-54085 row. ^f2

- The CVE-2024-54085 row assigns "10.0" and "CWE-290" (PDF p.1, same table). As of March 13, 2025; AMI severity/classification, not an observed attack rate. ^f3

## Views

- AMI presents the named versions as remediation. It supplies neither an OEM delivery schedule nor confirmation that a particular downstream server model contains the fix. ^v1

## Summary

This short advisory supplies the upstream patch boundary and the earliest public-document date. It distinguishes the SPx BMC fixes from the adjacent Aptio UEFI issue and its BKC version. The March 13 revision date should not replace March 11 as first publication, and neither date proves when each OEM incorporated the changes or when an operator installed them.

## Key numbers

- SPx 12.7+ / 13.5 are the stated CVE-2024-54085 fix branches; 10.0 is the vendor CVSS 4.0 score (PDF p.1).

## Methods and limits

A version table and document history only. No private report date, OEM build-release date, deployment count or exploitation evidence.
