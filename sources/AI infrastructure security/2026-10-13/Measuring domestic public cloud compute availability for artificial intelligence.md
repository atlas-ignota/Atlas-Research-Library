---
type: "source"
kind: "report"
title: "Measuring domestic public cloud compute availability for artificial intelligence"
author: ["Lehdonvirta, Vili","Wu, Boxi","Hawkins, Zoe Jay","Caira, Celine","Russo, Lucia"]
issued: "2025-10-29"
publisher: "OECD Artificial Intelligence Papers"
link: "http://dx.doi.org/10.1787/8602a322-en"
doi: "10.1787/8602a322-en"
report-number: "OECD Artificial Intelligence Papers No. 49"
license: "CC BY 4.0; third-party material excluded"
tier: 1
bib: "verified"
accessed: "2026-10-13"
areas: ["AI infrastructure security"]
topics: ["Cloud-provider safeguards and enforcement coverage"]
found-by: "codex-1"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Measuring domestic public cloud compute availability for artificial intelligence

**Provenance.** OECD methodological report; reading agent examined §§1–3 and root checked pp.8,17,21,24 and licensing. Node bibliography helper verified the DOI on 2026-10-13. [Publisher edition and PDF](https://www.oecd.org/en/publications/measuring-domestic-public-cloud-compute-availability-for-artificial-intelligence_8602a322-en.html). Full text wanted under this lane's no-fetch instruction.

**Who is behind it.** Oxford/Aalto, Tech Policy Design Institute and OECD researchers (p.3). Working-paper views belong to authors, not necessarily OECD members (p.2).

## Facts

- Proposed measurement "does not quantify the exact number available" (p.24). October 2025; original limitation. ^f1
- Cluster-size information is confidential and rarely disclosed (p.17): "public cloud providers consider this information highly confidential". October 2025; authors' assessment, repeating Lehdonvirta, Wu and Hawkins (2024), [Compute North vs. Compute South: The Uneven Possibilities of Compute-based AI Governance Around the Globe](https://ojs.aaai.org/index.php/AIES/article/download/31683/33850/35747). The earlier study was only skimmed in this pass. ^f2
- Pilot covers 187 regions, six providers, 39 economies, October 2023 (p.8): "187 cloud regions" (same page). Original pilot. ^f3

## Views

- Lehdonvirta and colleagues favor a low-cost availability indicator while acknowledging its quantity limit (pp.8,24); no numerical confidence. ^v1

## Summary

The report distinguishes public-cloud resource availability from the quantity of computation physically deployed. This makes it a useful check on claims that a list of providers or cloud regions measures the reach of a safety intervention. Its pilot establishes which accelerator types can be obtained in particular places; it cannot provide an installed-capacity denominator.

This implies a concrete division of research tasks. Provider documentation can establish the scope of a rule or filter. Hardware estimates can approximate the capacity owned by a company. Neither source by itself establishes how much capacity belongs to the eligible service, how many customers enabled a safeguard, or whether a malicious operator can route around it. These are this lane's deductions from the measurement boundary.

A coverage study should specify its unit before collecting provider names. Peak accelerator performance, realized compute-hours, inference requests and high-risk task attempts answer different questions. The numerator should use the same unit as the denominator and retain service exceptions, disabled controls and private deployments. A contractual right to terminate is another variable: it establishes an intervention endpoint, while detection and response still need operational evidence.

The report's transparent absence of quantities is therefore useful evidence of a data gap. It should prompt a bounded scenario or an explicitly unknown coverage estimate, rather than converting the existence of an advertised GPU region into proof that an equal fraction of worldwide computation is protected.

## Key numbers

- 187 regions / six providers / 39 economies; October 2023 pilot (f3).
- Nine-provider proposed scope exceeds 70% of general public-cloud spending, not AI capacity (pp.8,21).

## Methods and limits

- Availability gathered from provider websites/customer interfaces; presence is not quantity (pp.8,24).
- Private and government facilities are outside scope; equal region counts can hide unequal scale.
- No safeguard deployment or monitoring effectiveness measured.
