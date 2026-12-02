---
type: "source"
kind: "paper"
title: "Destabilizing Power Grid and Energy Market by Cyberattacks on Smart Inverters"
author: ["Hui, Xiangyu","Karumba, Samuel","Chau, Sid Chi-Kin","Ahmed, Mohiuddin"]
issued: "2025-05-20"
publisher: "arXiv"
arxiv: "2505.14175"
doi: "10.1145/3679240.3734613"
related-doi: "10.1145/3679240.3734613"
link: "http://arxiv.org/abs/2505.14175"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Distributed energy resource compromise and grid stability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
read-edition-link: "https://arxiv.org/html/2505.14175v1"
---

# Destabilizing Power Grid and Energy Market by Cyberattacks on Smart Inverters

## Provenance

Dot Escher draft sampled against the extended arXiv v1, principally §§3.3 and 4.2. The helper also supplies DOI 10.1145/3679240.3734613 for the published version; no edition comparison was performed.

## Who is behind it

The authors model power-system and market consequences using historical Australian data. The paper’s simulated consequences are distinct from a demonstrated coordinated compromise.

## Facts

- The analysis uses active service facilities in an “unnamed Australian state”; the inspected facility table and discussion cover October 2023–September 2024 (§3.3 and Appendix A.1). This corrects the draft’s §4 location for that passage. Original source; as of 2025-05-20. ^f1

- Aggregate frequency modeling assumes "uniform frequency"; load inertia comes from an inherited regression, not direct measurement (§4.2). Original source; as of 2025-05-20. ^f2

## Views

- Library assessment: dynamic protective capacity is a useful design question. The model’s assumptions and uncertain inertia must accompany consequence estimates. ^v1

## Summary

The analysis combines historical service and generation information with an aggregate frequency model. Its single-mass representation assumes a common grid frequency, and inertia enters through a model rather than comprehensive direct measurement. Such work is useful for asking whether reserve provisioning follows changing generation and contingency exposure. It does not by itself establish the frequency or realizability of simultaneous smart-inverter compromise, nor the damage from a real attack. One region and one historical period also constrain transfer to other grids.

## Key numbers

October 2023–September 2024 facility data (§3.3; f1); uniform-frequency assumption (§4.2; f2).

## Methods and limits

Historical input data with a single-mass frequency approximation (§4.2). No field attack, mitigation experiment, restoration outcome or independent model replication was checked.
