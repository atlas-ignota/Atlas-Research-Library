---
type: "source"
kind: "report"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Trade-secret litigation and interim remedies at AI firms"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Waymo LLC v. Uber Technologies, Inc. — Order Granting in Part and Denying in Part Plaintiff’s Motion for Provisional Relief"
author: ["Alsup, William"]
issued: "2017-05-11"
publisher: "United States District Court, Northern District of California"
link: "https://cases.justia.com/federal/district-courts/california/candce/3%3A2017cv00939/308136/433/0.pdf"
report-number: "3:17-cv-00939-WHA, Document 433; public redacted filing May 15, 2017"
---

# Waymo LLC v. Uber Technologies, Inc. — Order Granting in Part and Denying in Part Plaintiff’s Motion for Provisional Relief

**Provenance.** Public 26-page judicial order, located by exact-case searches and read in its PDF extraction. Signed May 11; public redacted version filed May 15. Later settlement and criminal proceedings are separate works: [[Uber and Waymo Reach Settlement (2018)]] and [[Levandowski trade-secret guilty plea and sentence - DOJ (2020)]].

**Who is behind it.** Federal trial judge assessing provisional relief on an expedited record. These are preliminary assessments, with disputed evidence and redacted technical details, rather than a jury verdict on all asserted secrets.

## Facts

- The order describes authorized repository access followed by copying: "On December 11, 2015, Levandowski equipped his work laptop with TortoiseSVN" (p.3). It records over 14,000 files, 9.7 GB total and 2 GB from lidar subdirectories; a portable device connected December 14 and the work laptop was reformatted December 18. As of May 2017; original judicial account of forensic evidence, not an independently repeated examination. ^f1
- First stated forensic discovery: "Around October 2016, Gary Brown, a forensics security engineer at Google, discovered the aforementioned downloading" (p.5). The December 11, 2015 download therefore preceded discovery by about ten months; October's day is unspecified. Employee departures had prompted investigation. As of May 2017; original court account. ^f2
- A supplier's misdirected email arrived "On December 13" (p.5), carrying circuit-board drawings concerning Otto/Uber. This was later evidence of possible use, not the first discovery of downloading. Waymo sued February 23, 2017; the order accepts its explanation that it waited for indications of use (pp.19–20). As of May 2017; original judicial chronology. ^f3
- The court expressly limits the result: "few have been traced into the accused technology" (p.2, of 121 asserted secrets). It finds serious questions about particular design similarities, rather than treating all downloaded files as proved secrets or incorporated technology (pp.13–17). As of May 2017; original provisional finding. ^f4

## Views

- Alsup reasons that consulting retained personal copies can convey design knowledge without placing files on Uber servers; server searches alone do not resolve misuse (p.18). This is an evidentiary mechanism, not proof that every file was used. ^v1
- Alsup distinguishes specific protectable implementations from general engineering principles; he rejects some claimed secrets as basic optics (p.17). The remedy includes employee interviews and accounting for information disclosed orally, alongside return of files and restrictions on Levandowski's lidar work (pp.22–25). ^v2

## Summary

The order provides both a concrete copying route and an unusually useful discovery chronology. A departing engineer used normal work access to collect lidar development files, transferred material to personal equipment and erased the work machine. Later personnel departures triggered a retrospective forensic investigation. Discovery of the download and evidence suggesting use at a competitor were separate events, approximately two months apart.

The court considers the taking strongly supported but narrows interim relief because only some information appears protectable and only a small subset has been connected to Uber's technology. It also explains why copying source files into a receiving company's repository is an incomplete test of research-IP transfer: an employee can consult a personal copy or remember implementation details.

## Key numbers

- Over 14,000 files; 9.7 GB overall; 2 GB lidar subdirectories (p.3).
- About ten months from principal download to stated forensic discovery (pp.3,5; calculated, not a reported response metric).
- 121 asserted secrets; no validated count of implemented stolen secrets (p.2).

## Methods and limits

Expedited civil evidence and provisional equitable findings. Redactions prevent independent technical comparison. Do not read the subsequent settlement as ratifying every preliminary finding; do not infer that acquisition of all files produced a working lidar system.
