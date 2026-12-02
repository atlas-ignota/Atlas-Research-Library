---
type: "source"
author: ["Emerson"]
publisher: "Emerson"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Ovation™ Safety Instrumented System (SIS) with Electronic Marshalling"
issued: "2025"
report-number: "PWS_009075 [5]"
link: "https://www.emerson.com/content/dam/emerson/pt/corporate/shared-assets/documents/pws_009075-ovation-safety-instrumented-systems.pdf"
tier: 2
---

# Ovation™ Safety Instrumented System (SIS) with Electronic Marshalling

**Provenance.** Original corporate datasheet, read by parallel reader; parent checked fetched text. Date is the document's copyright year.

**Who is behind it.** Emerson technical sales material; TUV/exida certification claims are vendor-reported here.

## Facts

- SIS “remains architecturally separate” (p.1). Safety application logic executes on separate CHARMs Smart Logic Solvers with a local safety network. As of 2025; original vendor architecture. ^f1
- Downloads/upgrades are constrained by “a keylock switch that restricts how and when the CSLS can be unlocked for downloads and upgrades.” (p.2). Original vendor control description. ^f2

## Views

- Emerson advocates integration with Ovation engineering while retaining safety-system separation. No adversarial confidence estimate. ^v1

## Summary

This is a separate programmable safety-controller design using common Ovation Developer Studio engineering and an interface controller. The keylock is a concrete configuration-authority boundary to verify locally. Architectural separation alone does not establish an air gap or protection against shared engineering compromise. The datasheet does not establish a particular plant's boiler trip programming, generator relay chain or installed key position.

## Key numbers

- SIL3-capable safety logic; rating is distinct from cyber resistance.

## Methods and limits

Product specification, not independent test or installed-design audit.
