---
type: source
kind: paper
title: "Risk-based safety scoping of adversary-centric security testing on Operational Technology"
author: ["Staves, Alexander", "Gouglidis, Antonios", "Maesschalck, Sam", "Hutchison, David"]
issued: 2024-06
publisher: "Safety Science"
link: "http://dx.doi.org/10.1016/j.ssci.2024.106481"
doi: "10.1016/j.ssci.2024.106481"
accessed: 2026-10-12
license: "CC BY 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["OT asset discovery and active scanning risk"]
found-by: "codex-1"
written-by: "gpt-6 (Codex); full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Risk-based safety scoping of adversary-centric security testing on Operational Technology

**Provenance.** Read §§4.1/5.2.3 and conflict declaration in the [author-uploaded published paper](https://www.researchgate.net/publication/381068073_Risk-based_safety_scoping_of_adversary-centric_security_testing_on_Operational_Technology); Lancaster repository verified metadata. Safety Science 174, 106481. On 2026-10-12 the full-text pass checked f1–f3 and v1 against the Lancaster EPrints accepted manuscript (31 pp.; the publisher PDF, ScienceDirect, Wayback and ResearchGate copies all returned 403). All quotes match. The journal page numbers in f1–f3 could not be checked against that edition, so accepted-manuscript (AM) pages were added: f1–f2 AM p.14, f3 AM p.6. v1's location was widened from §5.2.3 to §5.2.3/§6.2.6 plus §§4 and 6.2, because the hazard-analysis and per-device testing proposal sits in the method and framework sections. Bib is now verified, and issued changed from 2024-02-29 to the issue date 2024-06. Full text: Risk-based safety scoping of adversary-centric security testing on Operational Technology - Full text.

**Who is behind it.** Lancaster researchers with Bridewell/RHEA affiliations; declared no known competing interests. Security-testing practitioners favor scoped testing.

## Facts
- Nmap service/version enumeration, Nessus and OpenVAS disrupted ET-200S communications; recovery required "a complete power cycle and a master reset" (§5.2.3, p.10; AM p.14). As of 2024 publication; original lab observation. ^f1
- Nmap sent an "RDP Negotiation Request" (§5.2.3, p.10; AM p.14). OB121 prevented the Nessus/OpenVAS error state, but not this Nmap failure. Same date; original packet/configuration analysis. ^f2
- Water process components were "virtualised" (§4.1, p.4; AM p.6); PLC and TP1500 Basic PN HMI were physical. Same date; original setup. ^f3

## Views
- Staves and colleagues prohibit that Nmap enumeration feature on this ET-200S (§5.2.3, AM p.14; general rule §6.2.6). They propose hazard analysis and per-device testing (§§4, 6.2). No population-level confidence estimate. ^v1

## Summary
This is reproducible equipment disruption from ordinary scanner features, not a documented plant outage. Configuration and packet compatibility matter alongside traffic rate. It does not show that every Nmap port-discovery mode crashes controllers.

The paper offers a framework for scoping vulnerability assessments, penetration tests and red-team exercises in OT. The aim is as much testing depth as possible without putting safety or the physical process at risk. It borrows from safety engineering:
- a control-system HAZOP ((C)HAZOP) finds hazards that testing could trigger;
- fault tree analysis breaks each hazard into basic events;
- minimal-cut-set arithmetic gives an upper bound on the probability of the top event.

Basic events come in three kinds, each measured in a testbed:
- network-caused events: latency or packet loss from traffic volume and jitter;
- resource-exhaustion events: CPU load from particular scan types;
- incompatible-data events: input a device cannot handle, so it crashes.

A hybrid "Testing in Depth for ICS" (TiDICS) model crosses the Purdue Model's zones and levels with the Defense-in-Depth layers. This lets risk, permitted tools and rules of engagement be set layer by layer. The framework ends by choosing where testing happens (live plant, test environment, testbed, digital twin or document review) and fixing the rules of engagement.

The worked example is a Lancaster testbed water-tank scenario: a physical Siemens ET-200S PLC and TP1500 HMI, with the tank, pump, valve and sensor virtualised.
- **Traffic:** the PLC's latency rose sharply above about 25.6 KB/s of ping traffic.
- **Port scans:** four Nmap scan types loaded the PLC heavily, while UDP and TCP Connect scans were the safest.
- **Crashes:** Nmap service/version detection, Nessus and OpenVAS each put the PLC into an error state that needed a power cycle and master reset. Loading an error-handling block cured the Nessus/OpenVAS crash but not the Nmap one, so the authors class that Nmap feature as prohibited for that device.
- **HMI:** the HMI tolerated all of these.

Five industry interviewees found the framework usable. They named vendor involvement, asset-management maturity and scalability as limits, and some said they would require this kind of scoping from test providers. For defenders, the lesson is that safe active scanning in OT needs evidence for each device and each tool feature. Throttling traffic is not enough.

## Key numbers
- Three disruptive tools (§5.2.3); one illustrated physical PLC/HMI process (§4.1).
- ET-200S latency rises at about 400 packets/s of 64-byte ICMP packets (≈25.6 KB/s), with no packet loss until about 40,000 packets/s (≈2.56 MB/s). The HMI showed near-total packet loss at 1,000 packets/s (§5.2.1, AM p.9).
- With tolerances set arbitrarily at 3 ms (HMI) and 15 ms (PLC) under 25.6 KB/s of load: P(HMI latency > 3 ms) = 3.25×10⁻⁷ and P(PLC latency > 15 ms) = 1.06×10⁻⁸ (§5.2.1, eqs 12–13, AM p.11).
- Four of ten Nmap port-scan types (Window, ACK, FIN, SYN) were high-risk on the ET-200S. TCP Connect outliers (>100 ms execution time) were 9% of registered execution times (§5.2.2, AM pp.12–13).
- Five interview participants, with 5 to 46 years' experience (§7.1.1, AM p.21).

## Methods and limits
Firmware unspecified in the read sections; HMI scans caused no abnormal behavior. Timing-load tests and incompatible-packet failures are distinct. The full text confirms that no firmware version is given anywhere in the paper.
- **Narrow evidence base:** one testbed scenario with one PLC and one HMI.
- **Stress tests:** these used ICMP pings only, and the authors note that flooding active services might give different results. Only IP-based protocols were tested.
- **Probability figures:** the latency tolerances were set arbitrarily, and the jitter probabilities come from 15-minute runs fitted with a lognormal distribution.
- **Framework evaluation:** five semi-structured interviews only, justified by a usability-problem model. There was no deployment in a live plant, and the claim that the evaluation "affirmed the framework's precision, dependability, validity, and suitability" rests on that small qualitative sample.
- **Edition:** the text checked is the accepted manuscript, whose pagination differs from the journal's.
