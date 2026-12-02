---
type: source
kind: paper
title: "On the Necessity of Auditable Algorithmic Definitions for Machine Unlearning"
author: ["Thudi, Anvith","Jia, Hengrui","Shumailov, Ilia","Papernot, Nicolas"]
issued: 2021-10-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2110.11891"
arxiv: "2110.11891"
accessed: 2026-10-16
tier: 2
areas: ["AI security and control"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Auditable algorithmic definitions for machine unlearning

**Provenance.** Frontmatter follows bib-verified preprint. Read final USENIX Security 2022 version, pp.4007–4022: https://www.usenix.org/system/files/sec22-thudi.pdf . Parent read abstract/introduction and selected §7 discussion; delegated reader read abstract and §§7.2–7.4. Both versions belong to this work.

**Who is behind it.** University of Toronto/Vector Institute computer-security researchers. Peer-reviewed security work, not a regulator's compliance report. Affiliations checked on the final cover/byline; no funding assessment was made in the limited sections read.

## Facts

- Authors report that different datasets can yield the same model, so "one could unlearn without modifying the model at all" (final abstract). As of 2022 final edition; original technical finding under the paper's definitions, not a finding about every commercial model. ^f1
- They explain that immutable logging alone is insufficient because a party can "create a new log which forged the previous log" (§7.2). As of final edition; original threat-model argument, not evidence an FTC defendant actually forged a record. ^f2

## Views

- Thudi et al. argue that an auditable claim must concern a specified training/unlearning algorithm and its execution, rather than inference from final weights or a potentially forged trajectory alone (abstract, §7.4). ^v1
- They see verifiable computing and stronger provenance/information-flow controls as promising but incomplete directions (§7.2), with verification costs remaining a concern for ordinary users (§7.4). These are proposals, not a deployed regulator audit system. ^v2

## Summary

The paper challenges definitions of unlearning based only on a model's closeness to a model trained without selected data. If multiple datasets can lead to the same parameters or apparently consistent trajectory, that observation does not identify which inputs were actually used. A provider can then appear to meet a parameter-based condition without proving the intended process occurred.

The governance implication is narrower than a claim that trustworthy deletion is impossible. It calls for an auditable specification of the algorithm and process, with assumptions strong enough to exclude the relevant forgery. Its discussion says merely freezing one log may not suffice: a replacement log can be created, and information from an earlier computation can still support later computations unless provenance and information flow are constrained.

This is a useful check on proposed evidence for an unlearning remedy. A training log, changed output or resulting weight file needs an identified threat model and a reason the evidence cannot be supplied while retaining the forbidden information. The work does not analyze physical destruction of every previous model copy, independent hosts or inaccessible backups. Even a valid certificate about one unlearning computation would leave those custody questions separate.

## Key numbers

- No experimental performance number retained: experiment tables/figures were not checked in this limited read.
- Final version: USENIX Security 2022, pp.4007–4022; preprint record October 22, 2021.

## Methods and limits

Technical argument and experimental framework; proofs and experiments not independently reproduced or fully reviewed here. Claims are bounded to abstract and discussion actually read, with final-version context supplied by the publisher cover.
