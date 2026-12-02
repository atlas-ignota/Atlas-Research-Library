---
type: source
kind: report
title: "Enterprise Subscription Agreement — Terms of Service, effective August 31, 2021"
author: ["Cloudflare"]
issued: 2021-08-31
publisher: "Cloudflare"
link: "https://cfl.re/esa-2021-08-31"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Enterprise Subscription Agreement — Terms of Service, effective August 31, 2021

**Provenance.** Read relevant clauses in the historical template linked from Cloudflare's current enterprise-terms page. Redirects to the publisher-hosted PDF; its header reproduces a Wayback capture dated December 28, 2021. This is a public standard template, not a customer's executed order, and it does not cover all free-tier customers. No full text made: §12.7 labels agreement terms "Confidential Information of Cloudflare" despite the publisher's public historical link.

**Who is behind it.** Vendor-authored subscription agreement defining contractual allocations favorable to Cloudflare. Order forms and incorporated documents matter; the complete terms for any named 2021 customer were not obtained.

## Facts
- Services are Cloudflare's cloud solutions for performance/security/availability, with access governed by order forms and documentation (§§1.29, 2.1, PDF p. 4; exact anchor "Services listed in the Order Form(s)"). As of effective 2021-08-31; original public contract template. ^f1
- Cloudflare promises functionality "will not be materially degraded" and can replace/retire features only within that condition (§7.3, PDF p. 10). As of that edition; original template, not proof of compliance. ^f2
- Contract amendments require at least "ten (10) days" notice, with continued use treated as consent (§12.14, PDF p. 17). As of that edition; original contract-amendment mechanism, not a ten-day notice period for each WAF rule. ^f3

## Views
- The template allocates operation of the service to Cloudflare, includes warranty/limitation mechanisms and makes the order form control conflicting terms. It does not identify an emergency WAF approval procedure or expressly grant entry into customer-owned origin machines. This is the reader's descriptive inference from the clauses reviewed, not a court's interpretation. ^v1

## Summary
This is a historically relevant legal baseline rather than the exact authority for every Log4j rule change. The customer purchases a hosted security service operated by Cloudflare and governed by documentation. That makes routine provider-side rule maintenance plausible within the subscribed service, but the reviewed text does not contain a specific unlimited emergency-intervention clause. The concrete incident record says no additional action was required from WAF customers; it does not identify which executed document authorized each change.

The non-degradation warranty is a material constraint alongside the ability to update features. The amendment clause should not be confused with changing a rule under an existing service: a contract update and an operational configuration update are different objects. Liability exclusions and a preceding-twelve-month-fees cap appear in §8; whether they govern a particular customer or claim requires the actual order and applicable law.

Nothing here authorizes a provider to patch an unrelated origin server merely because it proxies traffic. The free-tier expansion also cannot be justified solely by an enterprise template. The proper conclusion is that the public operational record is clearer than the public executed-consent record.

## Key numbers
- Effective August 31, 2021; PDF contains a December 28, 2021 Wayback header.
- Ten-day advance notice for contract amendments, not demonstrated notice for mitigation rules (f3).

## Methods and limits
Relevant definitions, access, warranty, liability, confidentiality and amendment/order-precedence clauses read. No executed order, incorporated 2021 WAF supplement, or free-tier 2021 terms obtained. Filename/page numbers refer to the publisher's archived-PDF reproduction, not a current HTML edition.
