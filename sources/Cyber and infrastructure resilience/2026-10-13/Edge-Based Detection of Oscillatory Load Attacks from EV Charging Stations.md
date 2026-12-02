---
type: source
kind: paper
title: "Edge-based detection and localization of adversarial oscillatory load attacks orchestrated by compromised EV charging stations"
author: ["Sarieddine, Khaled", "Sayed, Mohammad Ali", "Torabi, Sadegh", "Atallah, Ribal", "Assi, Chadi"]
issued: 2024-02
publisher: "International Journal of Electrical Power & Energy Systems"
link: "http://dx.doi.org/10.1016/j.ijepes.2023.109735"
doi: "10.1016/j.ijepes.2023.109735"
arxiv: "2302.12890"
license: "https://www.elsevier.com/tdm/userlicense/1.0/"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-vehicle charging attacks, grid models and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
oa-url: "https://doi.org/10.1016/j.ijepes.2023.109735"
oa-version: "publishedVersion"
bib-checked: 2026-10-13
---

# Edge-based detection and localization of adversarial oscillatory load attacks orchestrated by compromised EV charging stations

**Provenance.** Read [arXiv v1 HTML](https://arxiv.org/html/2302.12890v1), especially §§3.3.1 and 4.2; checked publisher metadata for the February 2024 journal version. Preprint submitted 2023-02-24.

**Who is behind it.** Concordia, George Mason and Hydro-Québec researchers. Original co-simulation and detection study; authors evaluate their own synthesized attack data and defenses.

## Facts

- Charging stations are represented as "dynamic load blocks in Hypersim" (§3.3.1). Original co-simulation, 2023; physical grid and high-power chargers are modeled. ^f1
- The illustrative attack is an "84MW load on one bus" (§4.2). Original 9-bus simulation, 2023; the later Figure 10 discussion implies a different total, so avoid a universal charger count. ^f2
- After the assumed five-second detection window, damping begins after one further second; normal-range recovery takes two seconds: "requires 2s" (§4.2). Original simulation, 2023, not one second from attack onset. ^f3

## Views

- Sarieddine and colleagues recommend local detection and randomized command delays to reduce synchronized changes across operators. Their reasoning is that cloud-only defenses lack a complete view and can share the compromised control path. ^v1

## Summary

The study shifts attention from a single load step to repeated coordinated demand changes. It includes virtualized charging-management communications and a real-time grid simulator, making command timing and distributed mitigation explicit. Detection uses charger events and grid-frequency measurements.

Distributed command limits are a useful intervention candidate because they can reduce aggregate disturbance without needing to identify the original software flaw. Whether those limits survive compromise of charger firmware is a separate trust-boundary question. A defense inside the same compromised control stack should not automatically count as independent protection.

The work does not operate a physical fleet at tens of megawatts or demonstrate mechanical turbine damage. Its apparent recovery headline also needs a clock: detection, onset of damping and normal-frequency recovery are different endpoints. Its internal 84 MW example versus later half-total 48 MW statement warrants caution when converting the model into device counts.

Compare with [[MaDIoT 2.0 - Modern High-Wattage IoT Botnet Attacks and Defenses]] and the larger national-lab assessment. These studies collectively justify evaluating coordinated switching; they do not supply a single transferable capacity threshold.

## Key numbers

- 84 MW example: f2; 9-bus test.
- Five-second detection window plus one-second damping onset and two-second recovery: f3 and §4.2.
- Table 4's 99.4% detection accuracy is a synthetic-data result, not field reliability.

## Methods and limits

VMware communication layer and Hypersim/OpalTarget simulation; real charging histories inform synthetic data. Benchmark scale, trusted local defense and assumed available charging load limit deployment inference.
