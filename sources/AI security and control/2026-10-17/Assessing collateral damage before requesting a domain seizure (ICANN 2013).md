---
type: "source"
kind: "report"
title: "The value of assessing collateral damage before requesting a domain seizure"
author: ["Piscitello, David", "ICANN Security Team"]
issued: 2013-01-24
publisher: "ICANN"
link: "https://www.icann.org/resources/files/seizure-collateral-assess-2013-01-24-en"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["State infrastructure disconnection powers and service dependencies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The value of assessing collateral damage before requesting a domain seizure

**Provenance.** ICANN technical thought paper, read from its [three-page PDF](https://www.icann.org/en/system/files/files/seizure-collateral-assess-24jan13-en.pdf). Found following the mooo.com incident. The case counts are retrospective examples, not an original incident census.

**Who is behind it.** Piscitello writes for ICANN's Security Team, with domain-infrastructure expertise. ICANN has institutional reasons to preserve DNS stability. The paper does not endorse seizure as universally appropriate.

## Facts

- Its mooo.com case says service was suspended for "over 84,000" subdomain websites "not involved in counterfeiting or hosting child abuse material" (p. 1). Retrospective technical account, 2013; no counting or innocence-adjudication method supplied. See [[ICE Confirms Inadvertent Web Site Seizures (2011)]] for the contemporary attribution trail. ^f1
- It describes visitors being "redirected to a notice of seizure page" (p. 1). The displayed accusation creates potential reputational harm in addition to unavailability. No measured reputational-loss estimate or restoration interval is provided. ^f2
- For Jotform, investigation of one account reportedly interrupted the community, "estimated at over 100,000 users" (p. 1). Repeats the incident as a shared-service example; underlying Jotform record not read in this run. ^f3

## Views

- ICANN recommends mapping shared hosting, nameservers, non-web dependencies and possible interference with other investigations before executing orders (pp. 2–3). The reasoning concerns dependency scope, not a quantified average error rate. ^v1

## Summary

The paper explains why a precisely named legal target can still cause broad operational harm. Parent domains, shared service providers and nameserver dependencies can connect an enforcement action to users or services outside the intended case. Seizure notices can falsely associate unrelated sites with the alleged offense.

Its strongest use is mechanistic and procedural. The mooo.com and Jotform counts are examples without a representative action denominator, independent loss measurement or validated recovery timeline. They should not be pooled as a frequency estimate. The contemporaneous FreeDNS log supplies the mooo.com timing evidence that this paper lacks.

## Key numbers

Retrospective examples: over 84,000 mooo.com subdomains; estimated over 100,000 Jotform users (^f1, ^f3).

## Methods and limits

Technical guidance with case illustrations, no systematic event sample or original count validation. Full underlying legal records and Jotform history remain unreviewed.
