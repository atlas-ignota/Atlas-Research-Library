---
type: source
kind: paper
title: "BlackIoT: IoT Botnet of High Wattage Devices Can Disrupt the Power Grid"
author: ["Soltan, Saleh","Mittal, Prateek","Poor, H. Vincent"]
issued: 2018
publisher: "USENIX Association; 27th USENIX Security Symposium, pp. 15–32"
link: "https://www.usenix.org/conference/usenixsecurity18/presentation/soltan"
accessed: 2026-10-13
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# BlackIoT: IoT Botnet of High Wattage Devices Can Disrupt the Power Grid

**Provenance.** Read the [Princeton author PDF](https://www.princeton.edu/~pmittal/publications/blackiot-usenix18.pdf), especially §§3–4; bibliographic fields from USENIX. Author-PDF page numbers below differ from proceedings pagination.

**Who is behind it.** Princeton electrical-engineering and security researchers. Original simulation research; the studied botnet is assumed already available, not built or observed.

## Facts

- The summer-2008 Polish-grid case models a 1% demand increase, about 210 MW, using 210,000 assumed 1 kW air conditioners. Figure 12 reports "failures in 263 lines and 86% outage" (§4.3.1, author PDF p.10). Original simulation, published 2018; outage means share of initial demand unserved. ^f1
- The same increase in the 2004 Polish case produces a line failure but no outage; §4.3.1 describes "a single line failure" (p.10). Original comparison, 2018. ^f2
- Restoration simulations require approximately 30,000–60,000 bots in their illustrative island system to "disrupt the black start" (§4.2.2, p.10). Original simulation, 2018; dependent on governor settings. ^f3

## Views

- Soltan, Mittal and Poor argue that consumer-device control creates a grid-security dependency outside utility networks. Their modeled mechanisms include frequency imbalance, line overload, restoration disruption and increased dispatch cost; no empirical attack-frequency estimate. ^v1

## Summary

The paper established demand manipulation as a serious research question: compromising thermostats or high-power appliances could affect electricity service without first breaching a utility control center. Its famous Polish result is a scenario-specific model outcome, not a national blackout experiment or a general one-percent threshold.

The useful claim is conditional: a fleet of controllable loads can become a source of correlated electrical disturbance. Fleet acquisition, connected-device availability, already-running appliances, protections, dispatch and topology must be assessed separately. The two Polish cases themselves warn against transferring a numerical threshold across operating conditions.

Read with [[Not Everything is Dark and Gloomy - Power Grid Protections Against IoT Demand Attacks]] and [[MaDIoT 2.0 - Modern High-Wattage IoT Botnet Attacks and Defenses]]. Together they show why a survivability proposal needs adversarial load scenarios and realistic protection models. They do not establish months of service loss, permanent transformer destruction, or the size of a presently controllable household-device fleet.

## Key numbers

- 210 MW / 210,000 devices / 263 line failures / 86% unserved demand: f1, §4.3.1.
- Restoration bot count: f3; illustrative system, not an interconnection-wide estimate.

## Methods and limits

Separate dynamic-frequency and cascading power-flow studies; assumed device control. Subsequent papers challenge protection and cascade assumptions. Full text is wanted for a Claude import pass.
