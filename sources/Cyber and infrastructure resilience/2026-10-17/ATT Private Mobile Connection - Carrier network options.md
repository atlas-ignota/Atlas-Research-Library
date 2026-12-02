---
type: source
kind: webpage
title: "AT&T Private Mobile Connection"
author: ["AT&T"]
publisher: "AT&T Business"
link: "https://www.business.att.com/products/private-mobile-connection.html"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AT&T Private Mobile Connection

**Provenance.** Live carrier product page found through private-APN searches; read product options, security features and FAQ. No publication date is shown.

**Who is behind it.** Carrier selling the service. Architecture and availability claims are self-descriptions, not independent penetration tests or measured reliability.

## Facts

- Offers "Custom access point names (APNs)" and enterprise-LAN access for telemetry (Customer deployments). Original product description, accessed October 17, 2026. ^f1
- Options include "public, private, dynamic, static" addressing, MPLS/IPsec, private IP, firewall controls and traffic isolation (Benefits). Same date; original carrier specification. ^f2
- Core segmentation uses enterprise-specific Layer 2 tunnels/VLANs and VRFs; connections can combine "multiple VPN and Internet routes" (Security features / Flexibility). Same date; carrier description, no deployment validation. ^f3

## Views

- AT&T recommends the product for enterprise WAN extension, telemetry and backup. No quantified effectiveness estimate. ^v1

## Summary

The service includes several architectures, including public-IP and mixed internet/VPN designs. Its name alone cannot establish internet isolation. RAN encryption claims do not demonstrate application-to-operator encryption.

## Key numbers

No gateway exposure count, installed private-APN population or patch rate.

## Methods and limits

Undated live marketing page; actual provisioning, firewall rules, interconnection, roaming and support obligations require the relevant contract and configuration. See [[ATT Private Mobile Connection - Dedicated APN attachment 2017]] for a distinct historical contract, not assumed current terms.
