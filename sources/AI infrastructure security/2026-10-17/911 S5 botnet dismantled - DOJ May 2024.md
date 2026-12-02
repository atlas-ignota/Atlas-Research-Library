---
type: source
kind: report
title: "911 S5 Botnet Dismantled and Its Administrator Arrested in Coordinated International Operation"
author: ["U.S. Department of Justice"]
issued: 2024-05-29
publisher: "U.S. Department of Justice, Office of Public Affairs"
link: "https://www.justice.gov/archives/opa/pr/911-s5-botnet-dismantled-and-its-administrator-arrested-coordinated-international-operation"
report-number: "24-679"
accessed: 2026-10-17
tier: 1
areas: ["AI infrastructure security"]
topics: ["Botnet and malware takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
license: "U.S. federal government-authored release"
---

# 911 S5 Botnet Dismantled and Its Administrator Arrested in Coordinated International Operation

**Provenance.** Original DOJ announcement, found by targeted searches for the named takedown. Read the complete release in the browser; fetch-source returned a challenge/empty extraction rather than the article. Page now says updated February 6, 2025. The linked indictment is a separate work, read and noted separately.

**Who is behind it.** DOJ, FBI, DCIS and Commerce led the operation, with authorities in Singapore, Thailand and Germany. This is the prosecuting and disrupting institutions' account; the scale and fraud figures repeat charging records rather than an independent census. DOJ expressly says the indictment is an allegation. Microsoft, Shadowserver and Chainalysis are acknowledged investigation partners.

## Facts

- The charging-period network comprised millions of Windows computers associated with **over 19 million unique IP addresses**, including 613,841 U.S. IPs: "These devices were associated with more than 19 million unique IP addresses" (paragraph beginning According to an indictment). As of July 2022; repeats the [indictment](https://www.justice.gov/usdoj-media/opa/media/1353516/dl), not a concurrent device count. ^f1
- DOJ dates the alleged operation "from 2014 through July 2022" (same paragraph). As announced May 29, 2024; historical operating period, not proof of uninterrupted service through the arrest. The [IC3 chronology](https://www.ic3.gov/PSA/2024/PSA240529) separately identifies the Cloudrouter relaunch. ^f2
- Wang was "arrested on May 24" (opening). Event date May 24, 2024; original enforcement announcement, distinct from the May 29 publication date. ^f3
- Infrastructure included "approximately 150 dedicated servers worldwide" and "approximately 76" leased from U.S. providers (According to court documents). Historical architecture alleged in court records; these are servers, not residential exits or servers seized. ^f4
- Alleged seller receipts were "approximately $99 million" from 2018 through July 2022, in fiat or cryptocurrency (The indictment further alleges). Repeats indictment; sales receipts are not demonstrated net profit, and this is not the customers' loss total. ^f5
- Investigators linked a Ghana/U.S. laundering and smuggling scheme to hijacked exits used for AAFES orders. Fraud systems and investigators thwarted most of "approximately 2,525 fraudulent orders valued at $5.5 million", reducing actual loss to about $254,000 (Law enforcement initially focused). As reported May 2024; an identified buyer activity, not a representative customer sample. ^f6
- The operation "seized 23 domains and over 70 servers" (This operation was a coordinated multiagency effort). Original May 2024 enforcement claim; distinct from the historical 150-server inventory. ^f7
- DOJ reports having terminated the new service and "closed the existing malicious backdoors" (By seizing multiple domains). May 2024 claimed endpoint; the release supplies no device-by-device cleanup count or follow-up availability panel. It spells the new domain Clourouter.io; IC3 and the indictment use Cloudrouter/cloudrouter.io. ^f8

## Views

- FBI Director Christopher Wray calls it likely the largest botnet ever. That is a qualified institutional comparison without a common denominator across other botnets; the release's size evidence is cumulative IP addresses. ^v1

## Summary

DOJ describes a paid proxy marketplace that converted infected residential computers into apparently local traffic sources. Distribution used VPN-branded software and paid bundling; paying customers obtained access through a separate server infrastructure. The record identifies criminal applications including banking and payment fraud, harassment and illegal exports, but does not publish a customer roster or establish that all buyers were criminals.

The announcement provides three distinct scales: historical unique IP inventory, operational server infrastructure, and infrastructure actually seized. Its revenue window begins in 2018, narrower than the 2014–2022 service window. The arrest and infrastructure seizure in May 2024 concern both the historical service and its attempted reconstitution. The earlier July 2022 closure is a separate event. Although DOJ describes closing backdoors, the release does not measure how many infected devices were disinfected or how durable the stop proved.

## Key numbers

- Over 19 million unique IPs, including 613,841 U.S. IPs, associated with millions of computers (f1).
- Approximately $99 million alleged 2018–July 2022 receipts (f5).
- 23 domains and over 70 servers seized in the announced operation (f7).

## Methods and limits

Official operation report and summarized allegations. No sampling protocol for the 19 million, no unique customer denominator, no measured post-May-2024 recovery interval. The investigated AAFES case also shows that residential exits did not prevent every fraud control from firing.
