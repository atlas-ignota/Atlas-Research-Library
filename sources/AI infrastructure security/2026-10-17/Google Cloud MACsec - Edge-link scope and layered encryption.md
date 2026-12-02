---
type: "source"
kind: "webpage"
title: "MACsec for Cloud Interconnect overview"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/macsec-overview"
accessed: "2026-10-17"
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre transport encryption and interception boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# MACsec for Cloud Interconnect overview

**Provenance.** Read official page and helper text; last-updated stamp October 13, 2026 is a revision stamp, not an original issue date. Full text: Google Cloud MACsec - Edge-link scope and layered encryption - Full text.

**Who is behind it.** Provider configuration documentation, not an independent audit or a model-specific architecture disclosure.

## Facts
- Scope stops at the edge: "MACsec for Cloud Interconnect doesn't provide encryption in transit within Google." (opening). As of October 13, 2026 revision, read October 17; original service specification. ^f1
- Partner Interconnect encrypts Google edge to "the service provider's peering edge router"; customers must arrange protection through the provider network (Figure 2 and following paragraph). Same date/status; original. ^f2
- MACsec supports GCM-AES-256-XPN and GCM-AES-256; Google discourages the latter on high-bandwidth links because control-plane overload can cause "dropped packets" (Supported on-premises routers, table). Same date/status; original. Table row/value alignment checked against the structured publisher page. ^f3

- Circuit options are 10, 100 and 400Gbps (opening/Availability); the supported-router table specifies an SAK rekey interval of "28800 seconds". Same revision/access dates; original service specifications, not measured deployment coverage. ^f4

## Views
- Google recommends layering MACsec, IPsec and application protection, because their endpoints differ (How it works); operational recommendation, no confidence estimate. ^v1

## Summary
This distinguishes the dedicated edge link, the provider segment in a partner connection, and Google's own internal network. MACsec availability does not by itself show the feature is enabled or that an application is encrypted through every segment. The document covers configuration, key generation/rotation and circuit availability. It neither identifies model-weight flows nor claims that MACsec is their complete protection.

## Key numbers
- 10, 100 and 400Gbps circuits have different availability/ordering conditions (opening and Availability). The source table's SAK rekey interval is 28800 seconds; it is a specified parameter, not a measured deployment result.

## Methods and limits
Original vendor documentation; no deployed customer configuration or attack test examined.
