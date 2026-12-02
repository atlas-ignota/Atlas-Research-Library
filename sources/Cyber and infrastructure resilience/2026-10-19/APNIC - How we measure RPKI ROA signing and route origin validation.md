---
type: source
kind: post
title: "How we measure: RPKI ROA signing and Route Origination Validation"
author: ["Huston, Geoff"]
issued: 2023-11-09
publisher: "APNIC Blog"
link: "https://blog.apnic.net/2023/11/09/how-we-measure-rpki-roa-signing-and-route-origination-validation/"
accessed: 2026-10-19
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["BGP routing security and RPKI deployment"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How we measure: RPKI ROA signing and Route Origination Validation

**Provenance.** APNIC Labs' own explanation, found through measurement-method searches; read the article's ROA and filtering methods.

**Who is behind it.** Geoff Huston describes APNIC Labs' measurement system. APNIC operates a regional registry and promotes routing security; this is the measurement designer's explanation.

## Facts
- The filtering experiment is a "user-centric measurement rather than a network-centric measurement" (Measuring ROV-invalid filtering). As of 2023-11-09; original method: ad-delivered tests compare reachability of valid and invalid beacons. ^f1
- Attribution remains "a path measurement" because an upstream can produce the same result as the user's own network (same section). As of 2023-11-09; original limitation. ^f2
- The earlier beacon cycles include a "36-hour period"; the expanded Cloudflare platform uses permanently valid/invalid targets (same section). As of 2023-11-09; original experiment design. ^f3

## Views
- Huston argues that extensive anycast placement improves attribution by reducing intervening transit networks; it does not remove upstream ambiguity. ^v1

## Summary
ROA production is measured by comparing signed authorizations with RouteViews/RIS routes, aggregating by prefix, address span, network and economy. Filtering is measured through users' ability to reach controlled targets. Those are complementary observations with different denominators.

## Key numbers
- The 36-hour cycle is an experimental schedule, not an incident or restoration duration (f3).

## Methods and limits
Route collectors can miss invalid routes already discarded in transit. Beacon nonreachability can show upstream protection without local ROV. This page therefore cannot justify interpreting a country filtering percentage as the share of its ASes deploying filters.
