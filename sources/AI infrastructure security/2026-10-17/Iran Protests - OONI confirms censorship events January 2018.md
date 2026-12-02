---
type: source
kind: report
title: "Iran Protests: OONI data confirms censorship events (Part 1)"
author: ["Xynou, Maria", "Filastò, Arturo"]
issued: 2018-01-05
publisher: "OONI"
link: "https://ooni.org/post/2018-iran-protests/"
accessed: 2026-10-17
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

# Iran Protests: OONI data confirms censorship events (Part 1)

**Provenance.** Read OONI's report and its dated Telegram/Instagram tables; testing covers 28 December 2017–2 January 2018, with a 14 February update linking Part 2. Found while tracing the earlier Iranian Telegram ban. No DOI.

**Who is behind it.** OONI researchers analyze volunteers' network tests, openly linking underlying measurements. Internet-freedom mission; volunteer availability limits network coverage. This is independent of both Iranian officials and Telegram's usage claims.

## Facts
- Telegram's app and web interface were tested from “three local vantage points” (Blocking of Telegram). The table shows MCI AS197207 blocking on 31 December 2017; Irancell AS44244 remained accessible on 31 December and 1 January, then blocked on 2 January; Pars Online AS16322 was blocked by 1 January, with no earlier onset established. Original network-specific app TCP tests, alongside web-interface tests; not a national blocked-user share. ^f1
- Instagram blocking is documented on “7 different ISPs” across 1–2 January (Blocking of Instagram), with the table identifying earlier 31 December evidence on two networks. Facebook Messenger blocking predated the protests, while WhatsApp appeared accessible (their separate sections). Original tests; simultaneous restrictions do not establish collateral causation by Telegram filtering. ^f2
- Tor bootstrap time rose to “138 seconds” on 31 December and “273 seconds” on 1 January; all networks with tests showed direct Tor blocked on 2 January (Blocking of Tor). The report's preceding-six-month average was about 40 seconds. Original OONI bootstrap tests; the available networks are the denominator, not all Iranian networks. ^f3

## Views
- OONI recommends obfs4 bridges and Orbot bridge/VPN mode for app access (Circumventing censorship). This is a practical suggestion, not a measured nationwide success rate in this report. ^v1

## Summary
This short report gives unusually clear dates and network identities for Iran's winter Telegram ban. The three Telegram vantage points did not switch to blocking together: MCI was affected first, Irancell later, and the absence of older Pars measurements prevents precise onset there. The distinction guards against assigning a single national interruption time from a few observed failures.

The Tor tests show a related escalation from slow bootstrap to failed direct access, and the report points users to bridges. Instagram was separately restricted and Messenger had already been blocked. The source does not measure when Telegram was subsequently unblocked, how many users kept access through proxies, or the fraction of Iranian users unable to communicate. The later April–June episode and its provider telemetry are covered in [[Censorship and Collateral Damage - Analyzing the Telegram Ban in Iran]].

## Key numbers
- Three Telegram vantage points; seven networks in the Instagram findings; respective sections/tables.
- Tor bootstrap 138 seconds on 31 December and 273 seconds on 1 January; Blocking of Tor.

## Methods and limits
App TCP connections, web-connectivity checks and Tor bootstrap are distinct endpoints. The HTML table's explicit date/ASN/app columns were checked. Small volunteer sample and missing dates prevent population estimates and full duration estimates.
