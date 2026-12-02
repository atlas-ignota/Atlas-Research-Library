---
type: source
kind: paper
title: "Insecurity of Lost/Stolen Phone Reporting Services: Vulnerabilities, Attacks, and Countermeasures"
author: ["Chen, Min-Yue","Hu, Yiwen","Chen, Yu-An","Li, Chi-Yu","Xie, Tian","Tu, Guan-Hua"]
issued: 2026-06-20
publisher: "Proceedings of the 24th Annual International Conference on Mobile Systems, Applications and Services"
link: "http://dx.doi.org/10.1145/3745756.3809220"
doi: "10.1145/3745756.3809220"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Insecurity of Lost/Stolen Phone Reporting Services: Vulnerabilities, Attacks, and Countermeasures

**Provenance.** Original authors' abstract read in the [coauthor university repository](https://scholar.nycu.edu.tw/zh/publications/insecurity-of-loststolen-phone-reporting-services-vulnerabilities/). Bibliographic helper run by the reading sub-agent on the DOI; title matched. ACM PDF returned 403 and checked author pages provided no accessible copy. This is explicitly abstract-only; full paper not read.

**Who is behind it.** Six MobiSys authors, including NYCU researchers whose institution hosts the record. Peer-reviewed systems-security paper; repository describes experimental carrier-network research. Affiliations/funding and disclosure outcomes cannot be fully assessed from the abstract.

## Facts

- Authors report an experimental study across "three major U.S. carriers" and "six new vulnerabilities" (Abstract). As of the 2026-06-20 publication; original researcher claims, methods and full results not inspected. ^f1
- The abstract describes denial attacks on home-security gateways and new flagship phones: "Both attacks are experimentally validated on operational 5G/4G networks." (Abstract). As of publication; original claimed demonstrations, not criminal incidents observed in the wild. ^f2

## Views

- Authors argue reporting services themselves introduce security risks and propose backward-compatible countermeasures with a prototype. The abstract supplies no success-rate estimate or detailed prerequisites with which to assess generality. ^v1

## Summary

The paper examines the services that place lost/stolen devices on IMEI blacklists, rather than attempting to break handset cryptography. Its abstract reports six vulnerabilities spanning device, carrier and cross-carrier domains, with experiments involving three major US carriers. It describes two constructed attacks: blocking cellular home-alarm gateways so alarms cannot be delivered, and preemptively blocking new flagship phones at launch. The authors state both were validated on operational 4G/5G networks and describe a prototype for backward-compatible defenses.

The accessible material establishes the scope of the authors' claims and a strong lead for studying malicious exercise of blocking authority. It does not disclose the exact account privileges, ownership-verification failures, carrier identities, attack timing, sample sizes, success rates or repair outcomes needed to judge operational robustness. These details should not be imported from the conference review or news summaries as though the full experiment had been read.

This source therefore differs from a documented criminal misuse series. It is an academic report of practical demonstrations, with full-text verification outstanding. It provides no population estimate of wrongful blocks, no ordinary stolen-phone theft effect, and no successful-circumvention frequency. The open license in bibliographic metadata suggests a lawful archive route should exist, but the available publisher route was blocked during this run; the library marks the full text wanted so later readers can complete the methodological assessment.

## Key numbers

- Three carriers, six vulnerabilities, two attack demonstrations: abstract-reported, not full-paper verified (f1–f2).

## Methods and limits

- Abstract-only reading. No invented carrier names, exploitation details, success rates or field-crime prevalence. DOI metadata verified; CC-BY4.0 full text still not retrieved.
