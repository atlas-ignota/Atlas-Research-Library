---
type: "source"
kind: "webpage"
title: "FreeDNS News: mooo.com suspension and restoration, February 2011"
author: ["FreeDNS"]
issued: 2011-02-13
publisher: "FreeDNS"
link: "https://freedns.afraid.org/news/"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Blocking errors, appeals and service restoration"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# FreeDNS News: mooo.com suspension and restoration, February 2011

**Provenance.** Read the operator's rolling news page, specifically February 12–13, 2011 entries; separate later mooo.com incidents were excluded. Found through contemporaneous seizure coverage.

**Who is behind it.** The affected shared-DNS operator supplies direct operational timestamps, with an interest in explaining its outage. No independent probe or complete restoration census accompanies the entries.

## Facts

- February 12, 07:07:07 entry places suspension "on Friday February 11th at around 9:30 PM PST" and says it occurred "at the registrar level". Original operator record; date is explicit for start, unlike the news-page posting timezone. ^f1
- February 13, 19:16:12 entry: "It looks like service to mooo.com has just been restored." Original observation of restoration, cautiously worded. If the posting clock uses the same timezone, approximately 46 hours had elapsed; that interval is an inference, not a measured global outage. ^f2
- The restoration entry warns "as long as 3 days" across the Internet, citing "172800 glue TTL + 86400 A TTL". This is a prospective DNS cache-expiry tail after restoration, not evidence that every user recovered within that bound. ^f3

## Views

- FreeDNS says it never allowed the abuse alleged in the seizure context (February 12 entry). This is the affected provider's denial, not an independent adjudication of every hosted subdomain. ^v1

## Summary

The news log supplies stronger operational timing than rounded retrospective press accounts. It distinguishes registrar-level suspension, the operator's restoration observation and an expected cache tail. Neither the affected-site count nor a population error rate appears in these entries. The often repeated 84,000 count must come from a different source.

The service-restoration claim concerns the shared parent domain; individual users can remain affected while DNS caches expire. The page does not establish a globally observed final recovery time. Its explicit PST start and unlabelled posting timezone also limit precision when calculating the interval.

## Key numbers

Start: February 11 around 21:30 PST; restoration post February 13 at 19:16:12; predicted tail up to three further days (^f1–^f3).

## Methods and limits

Operator status posts, no denominator or sampled probe measurements. No 84,000 count, per-subdomain innocence audit, exact legal-order record or confirmed recovery tail.
