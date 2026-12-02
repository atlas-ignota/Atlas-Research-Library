---
type: source
kind: post
title: "The Security Risks of Internet-Exposed Solar Power Systems"
author: ["Forescout Research – Vedere Labs"]
issued: 2025-06-03
publisher: "Forescout Technologies"
link: "https://www.forescout.com/blog/the-security-risks-of-internet-exposed-solar-power-systems/"
accessed: 2026-10-13
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Security Risks of Internet-Exposed Solar Power Systems

**Provenance.** Read the complete original blog, found by following SUN:DOWN coverage to the vendor's distinct June survey.

**Who is behind it.** Security vendor's original internet-exposure research. Product marketing surrounds the findings; this is a Shodan-based visibility snapshot, not an audit of every device's vulnerabilities or compromise.

## Facts

- May 9, 2025 search found almost "35,000 solar power devices from 42 vendors" (§Internet-Exposed Solar Power Systems). Original survey; includes inverters, loggers, monitors, gateways and communication equipment. ^f1
- A more precise query filtering Sunny WebBox honeypots "yields 10,953 results" (same section); Europe accounts for 76% overall (overview). Original May 2025 snapshot; exposure is not confirmed takeover. ^f2

## Views

- Vedere Labs recommends: "Do not expose inverter management interfaces to the internet." (§Mitigation Recommendations). It also recommends patching, retirement when unpatchable and protected remote access; prescriptive advice rather than evaluated protection effectiveness. ^v1

## Summary

The survey supplies an empirical exposure count, but its unit is solar-related device interfaces. It is inaccurate to cite it as thirty-five thousand compromised inverters, a count of currently exploitable products, or an estimate of adversary-controlled megawatts. Reachability and product identification provide a starting point for authorized owner verification.

Its geographic concentration and discontinued-product examples are useful for selecting follow-up audits. They do not represent the whole deployed solar fleet: services mediated through vendor clouds can affect devices with no exposed local management interface. Indeed the blog distinguishes its survey from SUN:DOWN's cloud-based vulnerability research.

Protecting only publicly reachable interfaces leaves a shared-platform pathway unresolved. Conversely, multiplying exposed interfaces by an assumed residential rating can overcount: a logger or gateway may manage different capacities, and several interfaces can refer to related equipment.

The post repeats a SolarView banking-fraud incident from another publication, not independently investigated here. That incident should not become evidence of electrical service disruption. The most useful integration is to combine exposure discovery with measured control rights, firmware status and operating output, rather than turning search-engine results into a national consequence forecast.

## Key numbers

- Almost 35,000 interfaces, 42 vendors, 2025-05-09: f1.
- 10,953 honeypot-filtered Sunny WebBox results; 76% European: f2.

## Methods and limits

Shodan queries, product/location inference and a specific honeypot correction. Unknown representativeness and duplication; no tested malicious fleet, reliable capacity denominator or grid-effect experiment.
