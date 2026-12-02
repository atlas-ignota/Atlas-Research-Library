---
type: "source"
kind: "report"
title: "Adaptive Protection and Control for High Penetration PV and Grid Resilience (Final Technical Report)"
author: ["Sandia National Laboratories (SNL-CA), Livermore, CA (United States)","Reno, Matthew","USDOE Office of Energy Efficiency and Renewable Energy (EERE), Renewable Power Office. Solar Energy Technologies Office","Sandia National Laboratories (SNL-NM), Albuquerque, NM (United States)","USDOE National Nuclear Security Administration (NNSA)","Jimenez-Aparicio, Miguel","Patel, Trupal","Summers, Adam","Hernandez-Alvidrez, Javier","Wilches-Bernal, Felipe","Montoya, Armando","Dow, Andrew","Kelly, Daniel","Matthews, Ronald","Ojetola, Samuel","Darbali-Zamora, Rachid","Palacios II, Felipe","Flicker, Jack","Bidram, Ali","Paruthiyil, Sajay","Montoya, Rudy","Poudel, Binod","Rajendra-Kurup, Aswathy","Martinez-Ramon, Manel","Brahma, Sukumar","Bin Gani, Munim","Adhikari, Prabin","Gopalakrishnan, Ashok","Alkraimeen, Yazid","Dong, Yimai","Sun, Liangyi","Zheng, Ce","Oppedahl, Gary","Bauer, Daniel"]
issued: "2024-04-01"
publisher: "Office of Scientific and Technical Information (OSTI)"
link: "https://doi.org/10.2172/2382709"
doi: "10.2172/2382709"
report-number: "SAND2024-05240"
accessed: "2026-10-18"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Adaptive Protection and Control for High Penetration PV and Grid Resilience (Final Technical Report)

**Provenance.** DOE SETO project 36533 final report, SAND2024-05240. DOI metadata matches. Read abstract, HIL relay-setting implementation pp.73-77, LAMP test p.96 and field monitoring p.187; reader additionally reviewed protection and field-test chapters. This is a selective technical reading of a long report.

**Who is behind it.** Sandia, University of New Mexico, Clemson, Siemens CAPE and Emera researchers/engineers. DOE SETO-funded developers evaluating their own systems. Multiple technical branches must be kept separate.

## Facts

- The optimizer writes updated files that are "sent back to the relays" for SEL 751/351S devices (section 2.6.10.1, p.74). As of April 2024; original HIL implementation, with actual setting-write capability. This optimizer is not an LLM. ^f1
- In a separate SVM/Raspberry Pi HIL experiment, the "trip signal is received in Opal-RT" after approximately 28 ms for the described simulated fault (section 3.2.3, p.96). Same edition; simulated network actuation, not a utility field breaker trip. ^f2
- Field DSP results went "back to the control room for real-time monitoring" (section 6.8.1, p.187). Same edition; physical fault-classification/location demonstration at KAFB/Emera, without an explicitly verified RF-to-breaker command path in the reviewed setup. ^f3

## Views

- The authors argue local adaptive protection can reduce dependence on central communications during outages or cyberattack (chapter 3). This is a design motivation, not an adversarial-ML evaluation or proof of independent fallback. ^v1

## Summary

The report develops central settings optimization, local ML protection and fast fault-location methods. In HIL, Python updates physical SEL setting files and Modbus-connected virtual relays. A distinct local SVM classifies simulated faults and returns a trip to the simulator. A field DSP branch analyzes induced microgrid faults and returns results to monitoring. These are meaningful hardware and field demonstrations, but their different permissions cannot be collapsed into a deployed autonomous utility relay.

## Key numbers

- Approximately 28 ms for the specific HIL trip, p.96. No table-derived accuracy or field-generalization rate retained.

## Methods and limits

Simulation-trained classifiers, HIL and induced field faults; no operating-utility rollout or prompt-injection test. Classification success and monitoring do not independently establish field tripping. No full-text reproduction made; original [public report](https://www.osti.gov/servlets/purl/2382709) linked.
