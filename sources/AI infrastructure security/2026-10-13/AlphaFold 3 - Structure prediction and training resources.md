---
type: "source"
kind: "paper"
title: "Accurate structure prediction of biomolecular interactions with AlphaFold 3"
author: ["Abramson, Josh","Adler, Jonas","Dunger, Jack","Evans, Richard","Green, Tim","Pritzel, Alexander","Ronneberger, Olaf","Willmore, Lindsay","Ballard, Andrew J.","Bambrick, Joshua","Bodenstein, Sebastian W.","Evans, David A.","Hung, Chia-Chun","O’Neill, Michael","Reiman, David","Tunyasuvunakool, Kathryn","Wu, Zachary","Žemgulytė, Akvilė","Arvaniti, Eirini","Beattie, Charles","Bertolli, Ottavia","Bridgland, Alex","Cherepanov, Alexey","Congreve, Miles","Cowen-Rivers, Alexander I.","Cowie, Andrew","Figurnov, Michael","Fuchs, Fabian B.","Gladman, Hannah","Jain, Rishub","Khan, Yousuf A.","Low, Caroline M. R.","Perlin, Kuba","Potapenko, Anna","Savy, Pascal","Singh, Sukhdeep","Stecula, Adrian","Thillaisundaram, Ashok","Tong, Catherine","Yakneen, Sergei","Zhong, Ellen D.","Zielinski, Michal","Žídek, Augustin","Bapst, Victor","Kohli, Pushmeet","Jaderberg, Max","Hassabis, Demis","Jumper, John M."]
issued: "2024-05-08"
publisher: "Nature"
link: "http://dx.doi.org/10.1038/s41586-024-07487-w"
doi: "10.1038/s41586-024-07487-w"
accessed: "2026-10-13"
license: "https://creativecommons.org/licenses/by/4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Accurate structure prediction of biomolecular interactions with AlphaFold 3

**Provenance.** Parallel reader checked primary paper metadata and the [original supplementary methods](https://media.springernature.com/original/springer-static/esm/art%3A10.1038%2Fs41586-024-07487-w/MediaObjects/41586_2024_7487_MOESM1_ESM.pdf), Table 6, this session. Reading targeted compute provenance, not the whole results. Bib records a non-retraction [addendum](https://doi.org/10.1038/s41586-024-08416-7), not read here.

**Who is behind it.** Google DeepMind/Isomorphic Labs researchers reporting their own system; institutional commercial interests.

## Facts

- Table 6 reports "Training times (days on 256 A100s)": approximately 10, 3, 5 and 2 days for four stages (supplement printed p.29, PDF p.33). Original hardware/time disclosure, May 2024. ^f1

## Views

- The authors assess their model as improving biomolecular interaction structure prediction. This is a scientific performance claim, not an assessment of catastrophic misuse. ^v1

## Summary

The supplementary table provides a stronger resource trace than an unattributed FLOP figure: a particular hardware fleet and approximate durations for four training stages. These stages sum to about 20 days. That sum does not include all research, development or failed experiments, and hardware allocation does not by itself specify achieved operations.

Library calculation: 256 × 20 × 86,400 × 312×10¹² ≈ 1.38×10²³ operations at an assumed A100 peak rate. Its agreement with [[Risk Mitigation for Biological Design Tools#^f1]] does not verify that report's derivation or establish full utilization. This predictive scientific model supplies no demonstrated harmful outcome.

Stolen-model question, the published training configuration concerns the creation of a model, whereas the attacker may only need resources to operate already available weights. Neither quantity should be silently substituted for the other. The table is therefore useful for auditing development estimates, but insufficient for setting an inference-monitoring trigger. A further assessment would need the relevant deployed capability, observed operating workload and explicit accounting conventions. It would also need evidence that this predictive capability makes a material difference to the severe outcome being considered.

This distinction matters most when the policy's actual intervention occurs during deployment, long after somebody else has paid for training.

## Key numbers

- 256 A100s; approximately 20 combined stage-days (Table 6; f1).

## Methods and limits

Reported training configuration; utilization and actual FLOP accounting unverified here.
