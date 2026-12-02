---
type: "source"
kind: "report"
title: "TNOR Guard v.1.1.3: SERTIT-120 CR Certification Report"
author: ["Norwegian Certification Authority for IT Security"]
issued: "2022-05-12"
publisher: "SERTIT"
link: "https://www.commoncriteriaportal.org/files/epfiles/SERTIT-120%20CR%20v1.0.pdf"
report-number: "SERTIT-120 CR, Issue1.0"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TNOR Guard v.1.1.3: SERTIT-120 CR Certification Report

**Provenance.** Original Norwegian certification report on CC Portal, found by guard-specific search. Read certification, architecture, scope and testing sections. The public portal also lists a2025 maintenance report for 1.1.5; that report was only located, not substantively read.

**Who is behind it.** Norwegian certification authority validates System Sikkerhet's evaluation of Thales Norway's sponsored product. The public report references both classified and public Security Targets.

## Facts

- Guard1.1.3 met "EAL 4 augmented with ALC_FLR.3 and AVA_VAN.4" (p.1). Original certification 12 May 2022, expiring 12 May 2027 in this report. ^f1
- The architecture comprises "three separate hardware instances" with PikeOS separation kernels and guard software (p.9). Partitions isolate functions, messages and directions. Original evaluated architecture,2022. ^f2
- Evaluator sample testing was "about 21% of the total developer tests" (p.10); interfaces/subsystems and selected modules were tested 18–19 August 2021, ETR dated 18 March 2022 (pp.10,12). Original test record,2021–22; 21% is test sampling, not attack-detection performance. ^f3
- The evaluator describes public vulnerability searches for "application guard proxy" on26 May 2021 and 16 March 2022, plus methodological analysis and penetration tests (p.10). Original evaluation description; these search dates do not establish the beginning of the whole certification. ^f4

## Views

- SERTIT warns certification does not establish absence of vulnerabilities and users must check discoveries since issue (p.1). Its assessment is configuration- and environment-specific, with no probabilistic resistance estimate. ^v1

## Summary

This is a guard evaluation rather than a certificate for an isolated diode or kernel. The assessed architecture distributes software across three hardware units and uses PikeOS partitions and tightly constrained IPC to separate enforcement functions, message processing and directions of flow. It therefore offers a closer architectural comparator to a full channel controller than a bare optical diode.

The report describes the evaluator's inputs and activities: developer tests at multiple abstraction levels, sampled independent reruns, an independent vulnerability analysis and penetration testing. The reported 21% sample concerns developer test cases. It cannot be read as a measured share of possible attacks or as a security success rate. The 2021 testing and 2022 report dates provide dated milestones but no complete project duration or invoice.

As with other certification records, the verdict depends on exact software/hardware platforms, operating environment and guidance. The detailed test scenarios and classified portions of the Security Target are unavailable in this public record. The original certification is also distinct from later maintenance decisions for newer releases.

## Key numbers

EAL4 with systematic flaw remediation and AVA_VAN.4; approximately 21% independent sample of developer tests; 2021 test events and 2022 certification.

## Methods and limits

Public regulator summary, not independent testing in this session. Platform table and its row alignment were not used for platform-specific claims.
