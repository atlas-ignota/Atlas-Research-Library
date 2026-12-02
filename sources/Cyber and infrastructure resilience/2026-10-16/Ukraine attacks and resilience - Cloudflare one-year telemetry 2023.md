---
type: source
kind: post
title: "One year of war in Ukraine: Internet trends, attacks, and resilience"
author: ["Tomé, João","Belson, David","Berdan, Kristin"]
issued: 2023-02-23
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/one-year-of-war-in-ukraine/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Measuring cyber deterrence and national capacity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# One year of war in Ukraine: Internet trends, attacks, and resilience

**Provenance.** Original telemetry post read through fetch-source, focusing on WAF/attack trends and their denominators. Narrative values checked in prose; no chart-only number is used.

**Who is behind it.** Cloudflare researchers describe their own service telemetry. Vendor visibility is substantial but selected; it is not all Ukrainian traffic.

## Facts
- Mitigated application requests peaked March 8 at "1,300% higher than pre-war levels" (Cyber attacks rose; as reported 2023-02-23). Original telemetry; mitigated requests, not successful intrusions. ^f1
- On October 29, DDoS traffic was "39% of total traffic" to Cloudflare's Ukrainian customer websites (same section; 2022 event). Original service-specific denominator. ^f2

## Views
- The authors credit connectivity diversity, repairs and defensive assistance with resilience; this is a multi-factor interpretation. ^v1

## Summary
Filtered attack traffic continued and later rose again despite defensive support. That establishes persistence in observed attempts, not failure to preserve essential services. The dataset cannot identify the effect of the February AS-blocking order or distinguish a military intervention's contribution. Physical power cuts and rerouting also affect observed Internet traffic and should not be classified as cyberattack success by default.

## Key numbers
March 8: 1,300% increase; October 29: 39% customer-site traffic share.

## Methods and limits
Provider telemetry and routing analysis; customer selection and mixed physical/cyber causes limit national causal conclusions.
