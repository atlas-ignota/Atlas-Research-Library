---
type: source
kind: post
title: "What we know about Iran’s Internet shutdown"
author: ["Belson, David"]
issued: 2026-01-13
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/iran-protests-internet-shutdown/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Internet shutdown execution and residual connectivity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# What we know about Iran’s Internet shutdown

**Provenance.** Read fetched Cloudflare Radar article, found through shutdown searches. Source describes conditions through January 13, rather than final restoration.

**Who is behind it.** Cloudflare analyst reporting original CDN/resolver telemetry. Vendor has direct visibility, but its traffic sample is not all national traffic.

## Facts
- January 8 IPv6 announcements fell 98.5% at 11:50 UTC; overall traffic fell nearly 90% during 16:30–17:00 UTC, then to "effectively zero" around 18:45 UTC (connectivity section). Original measurements, 2026-01-08; no order timestamp. ^f1
- January 9 traffic from around 10:00 UTC was "less than 0.01% of pre-shutdown peaks"; resolver access briefly spiked (brief windows section). Original sample, peak baseline. ^f2
- Universities AS29068, AS12660, AS43965 and AS57745 briefly recovered from about 11:30 UTC, with traffic absent again after 15:00 UTC January 9 (same section). Original observations; intentional exemption unconfirmed. Source wording: "once again non-existent". ^f3

## Views
- Cloudflare describes a near-total international disconnection; its national wording should retain the telemetry boundary. ^v1

## Summary
Multiple stages culminated in traffic collapse, followed by small, short-lived exceptions.

## Key numbers
- 98.5% concerns IPv6 address space; 0.01% concerns traffic versus prior peaks (f1–f2).

## Methods and limits
HTTP, DNS and routing signals differ. No satellite population, domestic-NIN measurement or full-restoration endpoint.
