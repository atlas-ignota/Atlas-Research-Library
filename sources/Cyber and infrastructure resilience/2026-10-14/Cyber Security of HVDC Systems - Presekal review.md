---
type: source
kind: paper
title: "Cyber Security of HVDC Systems: A Review of Cyber Threats, Defense, and Testbeds"
author: ["Presekal, Alfan", "Jorjani, Mohsen", "Rajkumar, Vetrivel Subramaniam", "Goyel, Himanshu", "Cibin, Nicola", "Semertzis, Ioannis", "Ştefanov, Alexandru", "Palensky, Peter"]
issued: 2024
publisher: "IEEE Access"
link: "http://dx.doi.org/10.1109/ACCESS.2024.3490605"
doi: "10.1109/access.2024.3490605"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 2
bib: verified
accessed: 2026-10-14
areas: ["Cyber and infrastructure resilience"]
topics: ["HVDC and inverter protection under compromised control"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: unreviewed
standing: noncanonical
---

# Cyber Security of HVDC Systems

**Provenance.** Literature review found through HVDC protection-disable searches. Read the [author-hosted manuscript](https://palensky.org/pdf/Presekal2024a.pdf), especially methodology, control/communication description, attack classification and conclusions; followed its CARDS reference to the original report. Page numbers below are manuscript folios, not the final journal pagination. Other version: [final published PDF in TU Delft's repository](https://repository.tudelft.nl/file/File_d940832e-f007-4caf-9b07-e72ca47bdee2); only its public metadata was consulted, not its substantive body.

**Who is behind it.** TU Delft electrical sustainable energy researchers, supported by EU/UK HVDC-WISE funding. The authors work on power-system cybersecurity and co-simulation. The review favors further research on realistic cyber/physical integration; it is not an OEM schematic audit or installed-fleet census.

## Facts

- The manuscript's search starts with "46 articles" and retains "34 articles" after removing duplicates and unrelated work (Section I.B, p.2). As of the 2024 review; original literature-screening record for IEEE Xplore and Scopus, not all grey literature. ^f1
- Its attack classification comprises "FDIA, DoS, and replay attacks" (Section III.A, p.7). As of 2024; original review coding, not a count of documented field incidents. ^f2

## Views

- Presekal and coauthors judge protection-system security underexplored and propose testing how access to measurements or trip signals could "disable the system’s fault protection" (Section IV.B.3, p.15). Prospective threat assessment; no confidence probability or demonstration of a commercial hardware-trip bypass is given there. ^v1
- The authors warn that small/standard test systems do not establish applicability to operational systems and recommend realistic cyber ranges, integrated IT/OT co-simulation and validation under varied conditions (Sections III.C and IV.B, pp.14–15). Reasoning is the mismatch between modeled attacks and real intrusion stages; no quantitative transfer estimate is supplied. ^v2

## Summary

The review is most useful as a map of the limits of the HVDC cyber literature. It organizes work on manipulated measurements, delayed communication and replayed data, with attention to converters, damping controllers and load-frequency control. The screening method is transparent enough to interpret the scope: two scholarly databases and a restricted selection of article categories, rather than an exhaustive search of utility specifications and OEM manuals.

The authors distinguish modeled post-compromise control effects from realistic cyber attacks. Many studies begin with the ability to inject data already granted and examine the resulting power-system behavior. That establishes possible consequences under assumptions, not how an adversary reaches the relevant equipment or what an independent hardware channel would do.

Protection vulnerabilities are explicitly raised as a research gap. The recommendation concerning disabled fault protection is a hypothesis and research proposal, not a reported demonstration that firmware can defeat immutable analog trips in deployed HVDC stations. The review does lead to CARDS, whose original public wrapper provides commercial-controller HIL and a utility replica demonstration.

The paper supports a bounded finding: the literature reviewed here does not supply a complete inventory of semiconductor self-protection, comparator/gate-driver logic, protection computers, maintenance inhibits, breaker trips, reset paths and power supplies under hostile firmware. It also explains why results from small network models should not answer that inventory question. A new evaluation should include real protection hardware and explicit access assumptions, and should report whether the local device, converter station and surrounding grid survive as separate outcomes.

## Key numbers

- 46 initial articles and 34 retained articles in the author manuscript (Section I.B, p.2; f1).
- Three reviewed attack classes (Section III.A, p.7; f2). These are categories, not incident counts.

## Methods and limits

Systematic/bibliometric review, mainly journals and book chapters in IEEE Xplore and Scopus. This note uses the author manuscript, whose references and pagination can differ from the published edition. Its blanket statement on p.15 that DC circuit breakers have not been implemented is not adopted as a current fact; hardware deployment status would require separate verification. The DOI helper verified the final work's bibliography and reported retracted: false.
