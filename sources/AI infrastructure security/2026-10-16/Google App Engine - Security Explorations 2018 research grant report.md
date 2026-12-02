---
type: source
kind: report
title: "Google Vulnerability Research Grant: Google App Engine, Sep–Oct 2018"
author: ["Security Explorations"]
issued: 2018
publisher: "Security Explorations"
link: "https://www.security-explorations.com/materials/se-vrpg-gae-report.pdf"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Google Vulnerability Research Grant: Google App Engine, Sep–Oct 2018

## Provenance

Original report’s introduction, §3.23 on gVisor and §6 summary read; report body outside those sections was not comprehensively reviewed. Researcher’s project page independently labels this the failed 2018 GAE hacking attempt. Full text not reproduced: runtime examples include security-ticket material, which should not be carried into the shared library.

## Who is behind it

Polish vulnerability-research company funded for this work by a Google research grant. Google supplied access and funding; the report is candid about unsuccessful routes but is not an independent audit of all App Engine isolation layers.

## Facts

- The commissioned research budget was one calendar month. Exact source text: "1 calendar month" (1 Introduction). As of 2018; original source statement, not independently reproduced. ^f1

- The researchers inferred Java 8’s gVisor layer, tested a hypothetical stub-page route locally and did not obtain the intended overlap. Exact source text: "The maping could not overlap" (3.23 gVisor; original spelling). As of 2018; original source statement, not independently reproduced. ^f2

- The summary says no security compromise of Google systems or user data was achieved. Exact source text: "no security compromise of user data or Google systems achieved" (6 Summary). As of 2018; original source statement, not independently reproduced. ^f3

## Views

- Security Explorations judged the newer Java 8 isolation changes to raise the bar for attack, while recommending investigation of tightly integrated internal services. These are qualitative judgments after a bounded, incomplete investigation, without a confidence interval. ^v1

## Summary

The report supplies a useful negative result from a specialist human researcher team with an explicit month-long grant. It tests more than the syscall boundary: much of the work targeted older Java runtime communication services, and the authors say they spent their main bet on Java 7 endpoints. The gVisor section describes a source-informed local attempt whose necessary memory-layout manipulation failed. The summary recognizes that the investigation was incomplete. This is consequently evidence of work failing to compromise one production platform under a finite research budget, not a year of global gVisor security testing. The separate project page’s $100,000 in Google rewards concerns earlier 2014–15 vulnerabilities; it must not be assigned to this unsuccessful 2018 grant.

## Key numbers

One calendar month designated research time (§1); no grant amount or escape award disclosed in the read sections.

## Methods and limits

Scope emphasizes Java 7 and only one gVisor platform; KVM was omitted from the focused analysis. No active-detection test, full-system success denominator or modern configuration claim. Several report examples contain runtime tokens and were excluded from notes/full-text reproduction.
