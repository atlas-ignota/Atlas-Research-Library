---
type: "source"
kind: "post"
title: "Jumping NAT to Shut Down Electric Devices"
author: ["Katz, Uri"]
issued: "2022-09-20"
publisher: "Claroty Team82"
link: "https://claroty.com/team82/research/jumping-nat-to-shut-down-electric-devices"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Datacentre power and cooling management vulnerabilities"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Jumping NAT to Shut Down Electric Devices

**Provenance.** Original Team82 research on Dataprobe iBoot-PDU and its cloud service, followed from CISA’s advisory and read in the helper’s complete article text. Browser title “Bypassing NAT to Attack Dataprobe iBoot-PDUs” identifies the same article.

**Who is behind it.** Uri Katz, Claroty Team82 researcher. Claroty sells operational-technology security; this is a coordinated laboratory disclosure, with product-security promotion. The internet-census figures are repeated from Censys, not measured independently here.

## Facts

- Team82 found “seven vulnerabilities, all of which were disclosed to Dataprobe” (introduction). As of September 20, 2022; original research, CVE-2022-3183 through CVE-2022-3189. ^f1
- Outlet management has physical effect: “an electrical relay opens or closes the circuit to that specific outlet” (Code Execution on Internet-Connected Devices). As of September 2022; original description of tested product behavior. ^f2
- The cloud authorization check failed to bind the requester to its device: “the cookie does not have to be linked to any device” (Cloud Cookie). As of September 2022; original lab finding. An attacker still needs a valid cloud session; this is not a claim that cloud authentication never exists. ^f3
- Team82 reports “We now have the ability to expose all the cloud-controlled iBoot-PDU devices and exploit them remotely through their web interface” (PWNing All the Devices). As of September 2022; researcher’s demonstrated chain/capability claim, not evidence it attacked every customer. NAT/firewalls alone did not block this cloud-mediated route. ^f4
- The publication urged “update to Version 1.42.06162022” (Executive Summary). As of September 2022; original coordinated-disclosure recommendation. Later fixes appear in the separately noted CISA Update A and Trellix 2023 research. ^f5

## Views

- Team82 argues cloud connectivity must enter the facility threat model because a vulnerable management service can bypass network isolation and expose power switching. Its conclusion says successful exploitation could shut down servers; it supplies no quantified probability, operating-facility attack or hardware-damage result. ^v1

## Summary

The article explains two reachability routes to a power-distribution unit: a directly reachable web interface and an outward cloud connection that mirrors an otherwise private device’s interface. The lab first found unauthenticated code-execution weaknesses in firmware/web logic. It then found a cloud access-control flaw that let a valid user discover another device’s mirrored interface. This made the same device-side vulnerabilities relevant even behind NAT and firewalls.

The physical endpoint is outlet switching through relays: software control determines whether plugged-in equipment receives power. The research therefore supports a service-interruption path without compromising server software. The article’s claim about the cloud fleet is a capability inferred from a shared authorization defect, not a record of mass exploitation. It reports neither destruction of hardware nor a malicious data-centre incident. Its 2021 exposure totals come from Censys and should be attributed to that census, with its distinct denominator of routable IPv4 power switches.

## Key numbers

- Seven disclosed vulnerabilities; two listed at CVSS v3 9.8 (The Vulnerabilities).
- Initial recommended fixed firmware 1.42.06162022 (Executive Summary).

## Methods and limits

- Firmware and web-route analysis plus cloud authorization testing; practical exploit-chain account.
- Some technical details are image-only and absent from text extraction. No claim about their contents is used here.
- A cloud user session is required for enumeration. No measured fleet-wide incidence, damage or data-centre ownership classification.
