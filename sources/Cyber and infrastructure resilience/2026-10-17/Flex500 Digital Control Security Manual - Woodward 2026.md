---
type: "source"
kind: "report"
title: "Flex500 Digital Control: Security Manual"
author: ["Woodward, Inc."]
issued: "2026-01"
publisher: "Woodward"
link: "https://www.woodward.com/products/wp-content/uploads/sites/3/2026/03/B35238_A.pdf"
report-number: "35238, Revision A"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial remote access and isolation boundaries"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Flex500 Digital Control: Security Manual

**Provenance.** Official manual; read cover, family scope, security overview and installation warnings. January 2026 is the cover revision date; March is the hosting path. Complete reproduction permission was not established.

**Who is behind it.** Woodward's own security guidance; candid design limitations, not independent vulnerability testing.

## Facts

- The Flex500/505/Vertex family “shall not be considered a cybersecure product” (printed p.6; repeated for Flex500 p.16). Woodward attributes this to development predating current secure-development standards. As of January 2026; original vendor disclosure. ^f1
- Firmware integrity checking must occur outside the device: “the control cannot perform these verifications itself” (p.11). Original vendor specification. ^f2

## Views

- The overspeed shutdown must be “totally independent” of the prime-mover control system (p.3). Separate protection is required by the vendor; installed compliance is unmeasured. ^v1

## Summary

This manual explicitly covers the 505D/505XT and related control family. It calls for protected OT networks and safeguards around Ethernet, CAN, sensors and actuators. Service-tool authentication depends on the application (p.16). Its warning requires a separate overspeed layer; it does not specify that layer as mechanical, hardwired or immune to shared engineering access.

## Key numbers

- Revision A, January 2026; no installed-base measurements.

## Methods and limits

Manufacturer guidance, with no product-specific exploit demonstration or generator/boiler trip design.
