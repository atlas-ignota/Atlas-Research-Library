---
type: "source"
kind: "post"
accessed: "2026-10-16"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Supplier backdoors and post-incident integrity reforms"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Timeline of the xz open source attack"
author: ["Cox, Russ"]
issued: "2024-04-01"
publisher: "research!rsc"
link: "https://research.swtch.com/xz-timeline"
---

# Timeline of the xz open source attack

**Provenance.** Original reconstruction, updated April 3, 2024, read in full by parallel reader; writer checked timeline extracts and source links.

**Who is behind it.** Software engineer assembling public messages and commits. Coordinated sockpuppet interpretation is inference; no verified legal identity/state sponsor.

## Facts
- First innocuous patch October 29, 2021; co-maintainer README November 30, 2022; direct merges December 30 show access: "At this point we know they have commit access" (December 30 entry). Public-record reconstruction. ^f1
- Malicious 5.6.0 released February 24, 2024; 5.6.1 March 9; private discovery/report March 28; public disclosure March 29 (dated entries). Anchor: "2024-03-28". Approximately 33 days release-to-discovery, 34 to disclosure; calculated, not years of malicious deployment. ^f2

## Views
- Cox interprets pressure on the original maintainer and supporting personas as a sustained social-engineering campaign; state attribution remains unsupported. ^v1

## Summary
The chronology links trust accumulation, repository privileges, hidden payload delivery and pressure for downstream uptake. It separates years of relationship-building from weeks of malicious-release availability.

## Key numbers
2021–2024 campaign; February 24–March 28/29 malicious-release window.

## Methods and limits
Collin's later [[XZ Utils review notes - Lasse Collin]] corrects Cox: Jia signed 5.4.2 tags, but Collin created/signed those tarballs; preparation also predates February's final payload.
