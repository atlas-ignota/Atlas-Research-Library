---
type: "source"
kind: "post"
title: "Exposed Outlets: Don’t Let Attackers Turn You Off"
author: ["Ellzey, Mark"]
issued: "2021-07-28"
publisher: "Censys"
link: "https://censys.com/blog/exposed-outlets-dont-let-attackers-turn-you-off/"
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

# Exposed Outlets: Don’t Let Attackers Turn You Off

**Provenance.** Original Censys research, followed backward from Claroty’s iBoot-PDU report. Complete article text read; the vendor chart’s image-only values are not used here.

**Who is behind it.** Mark Ellzey, identified on the page as a principal security researcher with network-security engineering and software experience. Censys sells internet-asset discovery and exposure management; this is first-party scanner research with a product-promotion conclusion.

## Facts

- Censys found “2,617 active networked power switches listening on routable IPv4 addresses” (Analysis). As of July 28, 2021; original measurement with a rudimentary signature set, not a count of data centres or confirmed vulnerable PDUs. ^f1
- Its device set ranges “from professional rack-mounted hardware to small inconspicuous black boxes” (Analysis). As of July 2021; original sampling description, including consumer-grade equipment. ^f2
- For one vendor, Censys reports “73 internet-accessible ports, 50 of which would drop you into a management shell upon connecting” (Analysis). As of July 2021; original observed authentication exposure. These are ports, not necessarily 73 or 50 unique facilities, and no power-switching test is reported. ^f3
- Discovery used firmware/documentation, default certificates, HTTP authentication headers and page titles (Analysis); the article describes “a rudimentary set of search terms”. As of July 2021; original methodology. It notes OS-fingerprint mismatches consistent with devices behind routers or proxies. ^f4

## Views

- Ellzey argues organizations can overlook network power controls even while hardening servers and DDoS boundaries. His proposed mitigations are exposure monitoring, removing unnecessary services, restricting firewall access and disabling UPnP; no controlled reduction in incidents is measured. ^v1

## Summary

This is the original internet-exposure census repeatedly cited in later power-control vulnerability work. Censys started with retail products, inspected firmware and manuals for identifying markers, and searched its internet observations. It found 2,617 active networked power switches on routable IPv4 addresses. The result establishes a real publicly reachable management surface and includes some services that admitted a user to a management shell immediately.

The population is broader than data-centre PDUs: it includes consumer and small remote-site devices as well as rack hardware. The study does not establish whether the services belong to AI infrastructure, how many separate physical devices/facilities the ports represent, whether every exposed web interface is exploitable, or whether attackers actually switched power. Cloud-managed devices without directly exposed services are also outside this direct census. The findings are a historical floor for this search method, not a current global prevalence estimate.

## Key numbers

- 2,617 active networked switches (Analysis).
- One vendor: 73 accessible ports, 50 immediately exposing a management shell (Analysis).

## Methods and limits

- Signature-based routable IPv4 search; incomplete product coverage and potential proxy/router effects.
- No reported production shutdown, physical damage or data-centre-only classification.
