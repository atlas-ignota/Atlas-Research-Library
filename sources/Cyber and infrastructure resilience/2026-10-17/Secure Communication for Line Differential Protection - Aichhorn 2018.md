---
type: "source"
kind: "paper"
title: "Design, implementation, and evaluation of secure communication for line current differential protection systems over packet switched networks"
author: ["Aichhorn, Andreas","Etzlinger, Bernhard","Unterweger, Andreas","Mayrhofer, René","Springer, Andreas"]
issued: "2018"
publisher: "International Journal of Critical Infrastructure Protection"
link: "https://doi.org/10.1016/j.ijcip.2018.06.005"
doi: "10.1016/j.ijcip.2018.06.005"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Design, Implementation, and Evaluation of Secure Communication for Line Current Differential Protection Systems over Packet Switched Networks

## Provenance
DOI helper verified journal metadata and a matching work. Read the [author-hosted accepted/preprint PDF](https://www.mayrhofer.eu.org/publication/art-cip-2018-secure-power-line-protection/art-cip-2018-secure-power-line-protection.pdf), especially §§4–5 and Figures 4–6. Its title shortens line current differential to line differential and it is marked submitted November 27, 2017; journal metadata says December 2018, while the author's webpage lists August. These are versions/date fields of one work, not separate experiments. The author webpage contains text aimed at AI readers; that text was ignored and is excluded here. The bibliographic licence URL is a TDM licence, not an asserted open redistribution licence.

## Who is behind it
Authors affiliated with Johannes Kepler University, Salzburg University of Applied Sciences and Sprecher Automation R&D. Relevant protection/network/security engineering research, with a protection vendor connection through Aichhorn. This is a proposed architecture and controlled evaluation on a utility network, not an actual malicious field event or proof of installed protection coverage.

## Facts
- "Threats 4 and 5, delay attacks and packet dropping can not be covered by using IPsec." (§4.3, p.16, numbering in the PDF read). The authors distinguish authenticated message content from packet arrival time/availability. Original technical analysis, preprint dated 2017-11-27, final work 2018. ^f1
- Evaluation used a real Austrian utility MPLS network, but "the interfaces for both protection relays are routed to the same substation" (§5, p.18). Synchronization was assessed through relay PPS outputs and packet capture. Original controlled network experiment, not two separated operating substations under attack. ^f2
- The authors report approximately 3-microsecond synchronization accuracy (§5.1, p.18), and tests of an asymmetric-delay increment of 8 ns/s (§5.2, p.20/Fig.6). Exact passage anchor: "After 950 s the attack started injecting 8 ns/s." Original experimental report; this tests delay-detection behavior, not a measured destructive trip. ^f3
- "The maximum measured path delay corresponds to 2.685 ms." (§5.3, p.21), for a topology described as fourteen network devices and about 300 km of fibre. Original reported measured maximum in this setup, not a hard worst-case guarantee. ^f4

## Views
- Aichhorn and coauthors propose end-to-end cryptographic protection plus monitoring clock skew/path delay to detect attacks that cryptography cannot prevent (§§4.3–5.2). They recommend switching to backup protection when timing limits are violated; retaining protection assumes that backup is available and sufficient. ^v1
- Library interpretation: the study supports a limited tampering pathway—controlled delay can distort current alignment—and an evaluated detection concept. Its broad claim of safe operation should not be read as a complete independent relay/breaker qualification or proof against compromised relay firmware. ^v2

## Summary
This research addresses the integrity and timing of line-current-differential communications over packet networks. Differential calculations depend on comparing samples from the same instant. A channel can deliver authentic data while delaying one direction enough to distort clock alignment and create an apparent differential current. The authors separate these delay/drop attacks from interception, content manipulation and replay, which ordinary cryptographic tools address more directly.

They propose a synchronization and security architecture using end-to-end protection and monitoring of estimated clock skew and path delay. Controlled tests used a utility's MPLS network with several routed topologies. Both relay interfaces were brought back to one substation to simplify accurate timing measurement, an important qualification to the phrase real-life environment. The reported accuracy, maximum observed delay and small incremental asymmetric-delay test show feasibility under the evaluated conditions.

The proposed safe response to an exceeded communication/timing limit is backup protection. That is a functional fallback assumption, not a guarantee of equal speed or independence. Local distance/overcurrent backup may have different selectivity and clearing time, and total DC or whole-relay failure is outside the narrow communications defense.

The paper is useful because it includes controlled malicious-delay injection rather than merely naming attacks. It does not report a real malicious grid event, fault damage or full end-to-end hostile-control test. The empirical claims retained here are timing/detection measurements; the authors' broader safe-operation conclusion remains an assessment of their proposed architecture.

## Key numbers
- About 3 µs synchronization accuracy (§5.1, p.18); 8 ns/s incremental asymmetric-delay test (§5.2, p.20/Fig.6); maximum observed 2.685-ms path delay in the stated topology (§5.3, p.21), all f3–f4.

## Methods and limits
Controlled relay-interface/network measurements and injected delays. No fault-clearing success rate, false-trip count, fleet prevalence or hostile firmware test is established. Printed paper pagination retained despite downloaded preprint/journal title/date variation.
