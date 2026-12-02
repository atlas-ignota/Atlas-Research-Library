---
type: source
kind: paper
title: "On the Cost of Asset Discovery Techniques for Industrial Control Systems"
author: ["Chyzy, Jan", "Cook, Marco M.", "Pezaros, Dimitrios"]
issued: 2025-05-12
publisher: "2025 IEEE 8th International Conference on Industrial Cyber-Physical Systems (ICPS)"
link: "http://dx.doi.org/10.1109/ICPS65515.2025.11087898"
doi: "10.1109/icps65515.2025.11087898"
accessed: 2026-10-12
license: "https://doi.org/10.15223/policy-029"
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

# On the Cost of Asset Discovery Techniques for Industrial Control Systems

**Provenance.** Read [Glasgow repository metadata/abstract](https://eprints.gla.ac.uk/351916/) and indexed introduction only. [Open accepted PDF](https://eprints.gla.ac.uk/351916/3/351916.pdf) repeatedly timed out; methods/results tables were not read. ICPS conference May 2025; repository records first online 2025-07-30. Provisional tier until full reading. On 2026-10-12 the full-text pass read the whole accepted manuscript (the same Enlighten PDF, self-archived under CC BY 4.0; the licence field above is IEEE's version-of-record licence as returned by bib) and checked f1, f2 and v1 against it; all match. It added f3–f6, v2, Summary, Key numbers and Methods and limits; bib changed issued to 2025-05-12 and publisher to the ICPS 2025 proceedings. The PDF's cover sheet gives a deposit date of 26 March 2025. The accepted-manuscript text carries no recoverable page numbers, so locations are by section. Full text: On the Cost of Asset Discovery Techniques for Industrial Control Systems - Full text.

**Who is behind it.** Glasgow researchers; disclosed support includes Royal Academy of Engineering, Dstl, EDF, EPSRC and UKRI. Infrastructure/defense funders may shape priorities; no vendor-performance audit.

## Facts
- Abstract reports comparison of "ARP, ICMP and TCP-based scanning" plus SNMP. As of 2025 publication; original authors' study description, not independently verified results. ^f1
- SNMP allegedly sent "only sending one extra packet per device" and had second-lowest network overhead (Abstract). Same date; original reported result; baseline/denominator unverified. ^f2
- ARP baseline: "the ARP scan sent 255 packets with an average packet size of 42 bytes, translating to a throughput of 23.7 Bps (bytes per second)", averaged across all topologies (Sec. IV.A). Original measurement on the authors' testbed; one /24-sized subnet. ^f3
- TCP took "approximately 7.5 times longer than ICMP scans"; with a 10-port limit it sent "2550 packets during a single subnet scan (10 packets per IP address)" plus 255 ARP packets, average 54 bytes, "average throughput (additional network load) of only 33.1 Bps" (Sec. IV.A). Original measurement; port limit set by the authors. ^f4
- SNMP "took approximately 3 times as long as ARP", average packet "85 bytes"; PLC response time "3.5 - 4.6 times higher than for other techniques", while "the average packet delay for SNMP was the lowest among the techniques, averaging only 1 second" (Sec. IV.A–B). Original measurement; SNMP response-time error range is high because some PLCs lack SNMP support. ^f5
- TCP "packet loss rate was 3-5 times higher in complex and flat conditions than in the smaller networks" (Sec. IV.C). Original measurement; the "big" networks "were not big by industry standards". ^f6

## Views
- Authors assess SNMP as giving more precise device information despite slower discovery than ARP/ICMP (Abstract). No inspected confidence interval or operational-safety endpoint. ^v1
- Authors conclude "SNMP, especially if combined with other techniques like ARP, can provide an effective alternative technique to scanning industrial environments" and can be more suitable than TCP, which "introduces significant amounts of additional traffic load" (Sec. V). Authors' judgment; the measured TCP throughput (33.1 Bps, f4) is small in absolute terms, and effects on PLC operation were not measured. ^v2

## Summary
The paper asks what different active-discovery techniques cost an industrial network, measured as traffic and time rather than money. Instead of benchmarking commercial or open-source scanners, the authors wrote minimal Python scanners for four techniques (ARP, ICMP ping, TCP connection attempts to a small set of ports, and a single SNMP get request per host) and ran them against a physical testbed with Siemens S7-1200 and Schneider Modicon M221 PLCs and industrial switches, arranged in two larger topologies (flat star; mixed tree/ring/star) and three small ones. Traffic was captured with Wireshark to derive throughput, completion time, response time and packet delay.

ARP was fastest and lightest; TCP was slowest (about 7.5 times ICMP) and sent ten packets per address, though its absolute throughput was still only tens of bytes per second. SNMP returned the richest identification data (vendor, model, exact firmware) while adding roughly one packet per responding device, but completed about three times slower than ARP because PLC SNMP agents respond slowly, and devices without SNMP caused retries and timeouts. ARP, ICMP and SNMP behaved similarly across topologies; TCP showed packet loss three to five times higher on the larger networks. The authors conclude that SNMP, ideally paired with ARP, is a viable lower-overhead way to inventory ICS networks.

For defenders the practical point is that inventory quality and network load can be traded off by technique choice, and that a passive-plus-light-active combination can identify firmware versions without port scanning. The study does not show that any technique is safe for PLCs: it measures network overhead, not controller cycle time or process impact, which the authors leave to future work. SNMP discovery also depends on devices answering unauthenticated SNMPv1/v2 requests, which is itself a configuration weakness many operators would want to remove.

## Key numbers
- ARP: 255 packets, 42-byte average, 23.7 Bps throughput (Sec. IV.A; f3).
- TCP: ~7.5× ICMP completion time; 2,550 packets (10 per address) plus 255 ARP; 54-byte average; 33.1 Bps (Sec. IV.A; f4).
- SNMP: ~3× ARP completion time; n + 1 packets plus 255 ARP if all n devices support SNMP; 85-byte average; PLC response time 3.5–4.6× other techniques; ~1 s average packet delay, the lowest (Sec. IV.A–B; f2, f5).
- TCP packet loss 3–5× higher on the larger topologies than the small ones (Sec. IV.C; f6).
- Five topologies tested (two larger, three small); two PLC models (Sec. III.B, IV.C).

## Methods and limits
Short conference paper (accepted manuscript). Single small lab testbed with two PLC models; the authors note their "big" networks are not big by industry standards. Custom minimal scanners, so results describe the techniques as implemented (e.g. TCP limited to 10 ports), not tools such as Nmap or commercial OT platforms. Figures 2–3 report normalised averages; the number of runs, variance and confidence intervals are not reported in the text, and figure values are not given numerically. No measurement of PLC cycle time, process disruption or device crashes, so the paper does not establish operational safety. "Cost" means network overhead only; no labour or monetary costs. The SNMP approach relies on unauthenticated SNMP being enabled, and some ICS devices lack SNMP support. Some internal tension: SNMP's larger packets are said to add "greater load", yet the abstract ranks it second-lowest overhead; and TCP is called heavy in the conclusion despite low measured throughput.
