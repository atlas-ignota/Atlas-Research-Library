---
type: "source"
kind: "post"
title: "Smart car chargers. Plug-n-play for hackers?"
author: ["Stykas, Vangelis"]
issued: "2021-07-30"
publisher: "Pen Test Partners"
link: "https://www.pentestpartners.com/security-blog/smart-car-chargers-plug-n-play-for-hackers/"
tier: 2
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Smart car chargers. Plug-n-play for hackers?

**Provenance.** Original discoverer's post, found through EV charger/API searches; read the full research text and disclosure sections in the fetched page.

**Who is behind it.** Pen Test Partners is a security consultancy promoting its testing services. The author reports purchased equipment and original API tests; its claims about national-grid harm are assessments without a grid experiment.

## Facts

- The study bought "6 different brands of chargers" (opening, as of July 2021). It reports Project EV/Growatt charger locking and unsigned remote firmware delivery, and EVBox tenant-admin escalation reaching all chargers in that tenant (brand sections). Original tests, not a present vulnerability census. ^f1
- The large Growatt population is "roughly 2.9 million devices on it" (Project EV disclosure, July 2021). It is a platform-device claim; the page does not establish that these were all EV chargers or concurrently active loads. ^f2
- ChargePoint investigation stopped at GraphQL introspection: "We didn’t poke further than this" (Smart public chargers). Its approximately 150,000 own/roaming chargers describe business reach, not verified unauthorized switching authority. Original observation, July 2021. ^f3
- The authors state "All API flaws were remediated" (TL;DR, July 2021). This is their disclosure outcome, not independently retested here; physical-access hardware risks are discussed separately. ^f4

## Views

- Stykas argues synchronous charger switching could threaten grid stability, but supplies no measured aggregate MW change, grid base or validated blackout model in this post. ^v1

## Summary

The strongest evidence concerns missing authorization across cloud APIs, including access beyond the legitimate user's charger. It shows how shared services can create fleet-level authority. The population labels and tests differ by platform: tenant-wide access, platform device totals and a roaming network's size cannot be combined into one proven vulnerable charger fleet. No fleet-wide synchronized electrical experiment is reported.

## Key numbers

- Six brands tested; 2.9 million platform devices; approximately 150,000 own/roaming chargers: f1-f3, different denominators.

## Methods and limits

Researcher account with examples and disclosure reports; no independently audited fleet reach, control fan-out, concurrent charging MW or grid response. Findings are historical and reportedly patched.
