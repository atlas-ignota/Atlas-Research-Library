---
type: source
kind: report
title: "Residential Proxies in the Wild"
author: ["Sundvall, Nick","Brunsdon, David"]
issued: 2026-06-09
publisher: "Infoblox Threat Intel"
link: "https://www.infoblox.com/blog/threat-intelligence/residential-proxies-in-the-wild/"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Residential proxy networks and measurement limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Residential Proxies in the Wild

**Provenance.** Read the original article through fetch-source, from its June 9 title/byline through recommendations. Browser title is Examining residential proxies in Infoblox customer networks; the article heading/byline give Residential Proxies in the Wild. Found while following post-IPIDEA observations.

**Who is behind it.** Infoblox DNS threat researchers reporting on their own cloud customer telemetry. The company sells protective DNS and promotes it in the report. Customers are selected by its market footprint, and no absolute customer denominator is disclosed. Claimed AI demand and deliberate participation are not directly established by DNS alone.

## Facts

- In 2026, "over 65%" of Threat Defense Cloud customers queried domains used to access/orchestrate residential proxy networks (opening). **Customer networks with DNS indicators**, not 65% of devices infected, customers paying for proxies, or sessions proved to be relayed. ^f1
- Monthly queries grew from nearly 400 billion to "over 500 billion" between January 2025 and April 2026 (A Growing Presence). DNS-query volume is not proxy node count, successful traffic sessions or a measure of independent paying clients. ^f2
- Queries can expose both orchestration domains and domains accessed by outside proxy users because devices use the provider's recursive resolver (opening/visibility discussion): "domains accessed by the external proxy users". Protective policies can still act at that resolver. Scope depends on resolver use; the report does not assess universal visibility under encrypted external DNS. ^f3
- The count of customer networks querying ipinfo.ipidea.io jumped by 265% on January 23 and fell around the January 28 announcement (Figure 4 caption/narrative): "265%". The authors explicitly say they cannot explain the jump; it is not a measured growth in infected devices. ^f4

## Views

- Sundvall and Brunsdon report no overall reduction in proxy-related use after the IPIDEA action, but do not equate that ecosystem-wide DNS observation with IPIDEA itself remaining fully functional. They say the proportion of intentional participation is unknown. ^v1
- They recommend DNS-log review, application/extension/IoT review and policy-based controls. These are operational recommendations from a provider with relevant visibility; no intervention experiment measures stop rates or false positives. ^v2

## Summary

The report gives a network-defender view rather than an exit-marketplace census. DNS records reveal contact with proxy orchestration and, in some cases, destinations requested by remote customers. Thus a residential relay does not erase all evidence at the network hosting it. Resolver policies may still block disallowed destinations, and alert volume may increase because outside users introduce traffic the local organization did not choose.

The observations nevertheless require careful denominators. A customer network can contain many devices and can query a domain for reasons other than active relaying. Monthly queries can include repeated orchestration and retries, while domain lookalikes and opaque ownership weaken provider attribution. The article neither identifies the remote payer nor measures how many devices are enrolled. Its claim of continued ecosystem activity after IPIDEA is therefore compatible with disruption of particular brands or control paths. The unexplained January spike is a useful caution against treating visibility anomalies as a clean recovery timeline.

## Key numbers

- Over 65% of customer networks queried relevant domains; monthly queries rose to over 500 billion (f1–f2).
- A 265% one-day change concerns customer networks querying one domain, not physical devices (f4).

## Methods and limits

Proprietary cloud DNS telemetry, no absolute customer/sample size, no causally identified impact of disruption. Top-of-article wording frames growth as during 2025; the detailed section specifies January 2025–April 2026, retained here as the explicit interval.
