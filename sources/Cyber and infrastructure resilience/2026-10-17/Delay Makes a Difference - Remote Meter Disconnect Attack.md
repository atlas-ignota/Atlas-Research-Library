---
type: "source"
kind: "paper"
title: "Delay makes a difference: Smart grid resilience under remote meter disconnect attack"
author: ["Temple, William G.","Chen, Binbin","Tippenhauer, Nils Ole"]
issued: "2013-10"
publisher: "2013 IEEE International Conference on Smart Grid Communications (SmartGridComm)"
link: "https://doi.org/10.1109/SmartGridComm.2013.6688001"
doi: "10.1109/smartgridcomm.2013.6688001"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Delay makes a difference: Smart grid resilience under remote meter disconnect attack

**Provenance.** Read the [authors' project explanation](https://publish.illinois.edu/integrative-security-assessment/resilience-to-smart-meter-disconnect-attacks/) and [author-institution abstract](https://cispa.de/en/research/publications/67432-delay-makes-a-difference-smart-grid-resilience-under-remote-meter-disconnect-attack); bibliography verified by DOI helper. The original project PDF link, https://www.illinois.adsc.com.sg/papers/temple_sgc13.pdf, timed out on HTTPS and HTTP; publisher PDF returned an empty page. **The full paper was not read.** This note records the authors' own descriptions, not inferred results from later citations.

**Who is behind it.** Temple, Chen and Tippenhauer worked at the Advanced Digital Sciences Center in Singapore, affiliated with Illinois. Primary academic project summary; it promotes the group's proposed mitigation. Funding and complete model assumptions were not established from the material read.

## Facts

- The evaluated intervention adds “a random time delay at the meter” before connect/disconnect operations (project page, Our approach). As of the 2013 study; original modelled countermeasure, not proof of rollout or a head-end setting that an attacker cannot change. ^f1

## Views

- The authors report that a well-designed “time delay mechanism of two hours or less” greatly reduces attack magnitude while preserving routine operations (project page, Our results). As of 2013; attributed modelling finding. They reason that dispersed execution limits rapid aggregate load change and leaves time to detect and stop further commands. The full paper's assumptions and quantitative reduction were not verified in this run. ^v1
- Their summary also says ordinary outage patterns influence the ability to distinguish malicious events (Our results). The design is therefore conditional on detection and intervention capability, not a guarantee from random delay alone. ^v2

## Summary

This study proposes delaying remote supply-switch actions at the meter even when higher-level authentication has failed. The project page describes three delay distributions and evaluates optimal attacker behavior against them. Its two stated benefits are smoothing aggregate load changes and giving the utility time to interrupt an ongoing attack. The institutional abstract singles out a geometric delay mechanism. Neither accessible account reports a deployed field test, real bulk-grid response, or national meter threshold.

## Key numbers

- Two hours or less is the authors' stated delay scale; the retrieved page supplies no independently verified attack-reduction percentage.

## Methods and limits

- Primary summaries and abstract only. Distribution details, detector false alarms, cancellation authority and electrical dynamics cannot be assessed without the full paper.
- Related follow-on testbed-informed network modelling: [[A Risk Assessment Tool for Advanced Metering Infrastructures]].
