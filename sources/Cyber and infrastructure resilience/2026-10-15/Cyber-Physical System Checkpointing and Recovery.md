---
type: "source"
kind: "paper"
title: "Cyber-Physical System Checkpointing and Recovery"
author: ["Kong, Fanxin","Xu, Meng","Weimer, James","Sokolsky, Oleg","Lee, Insup"]
issued: "2018-04"
publisher: "2018 ACM/IEEE 9th International Conference on Cyber-Physical Systems (ICCPS)"
doi: "10.1109/iccps.2018.00011"
link: "http://dx.doi.org/10.1109/ICCPS.2018.00011"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
edition: "Author-hosted manuscript; conference DOI verified; final-edition equivalence unverified."
---

# Cyber-Physical System Checkpointing and Recovery

## Provenance
Imported escher draft. Delegated reader checked the author-hosted manuscript's model, threat assumptions, examples and related work; root reread state-estimation and drift passages. DOI verifies the 2018 conference work; final-edition equivalence remains unverified. Locators are physical PDF pages.

## Who is behind it
Kong, Xu, Weimer, Sokolsky and Lee are University of Pennsylvania researchers evaluating their design. NSF, Intel–NSF and ONR support is stated. Publication/adoption incentives accompany specialist expertise.

## Facts
- Recovery rolls forward a "consistent global physical-state" estimate, rather than restoring copied cyber memory (§II.B–III, pp.3–5). As of the 2018 manuscript; original mechanism. ^f1
- The system must be "observable" (p.3), history "securely stored" (p.5), detection available and actuators uncompromised (§IV). Same edition; original assumptions. ^f2
- DC-motor simulation and two Lego-vehicle experiments illustrate recovery; the protected state later "slowly drifts away" (§V/Figure 8, pp.6–9). Same edition; original experiment. ^f3
- Resetting attacked sensors is "beyond the scope" (§IV.B, p.6 footnote 1); synchronization uncertainty is omitted (§II.B). Same edition; original limits. ^f4

## Views
- Authors claim "wider applicability" compared with sensor-redundancy methods (§VI Related Work, p.9). Confidence is not quantified. ^v1

## Summary
Physical checkpointing must account for a plant continuing to evolve while a distributed checkpoint is collected. The paper estimates a consistent historical state and rolls it forward before generating new controls. It offers a mechanism for restoring a useful estimate after a detected sensor problem.

Its trust assumptions delimit recovery. History must remain protected, the system observable and actuators available. The approach does not repair the sensor. Later drift in the protected vehicle trace illustrates why a better estimate is not permanent removal of the fault.

The examples are simulation and vehicle traces rather than an industrial reliability demonstration. The consistency argument omits synchronization uncertainty. Recovery depends on the relationship among trusted history, current physical state and control authority; the paper does not establish snapshots of arbitrary plants or recovery when all evidence is corrupted.

## Key numbers
- Two vehicle experiments, one protected/one unprotected (§V/Figure 8, f3).

## Methods and limits
Model-based prediction; no repeated-trial reliability estimate, industrial deployment or sensor repair.
