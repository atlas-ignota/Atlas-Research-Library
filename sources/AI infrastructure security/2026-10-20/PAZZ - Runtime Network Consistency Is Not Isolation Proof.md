---
type: "source"
kind: "paper"
title: "Toward Consistent SDNs: A Case for Network State Fuzzing"
author: ["Shukla, Apoorv","Saidi, S. Jawad","Schmid, Stefan","Canini, Marco","Zinner, Thomas","Feldmann, Anja"]
issued: "2020-06"
publisher: "IEEE Transactions on Network and Service Management"
link: "http://dx.doi.org/10.1109/TNSM.2019.2955790"
doi: "10.1109/tnsm.2019.2955790"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Toward Consistent SDNs: A Case for Network State Fuzzing

**Provenance.** Imported from dot escher's PAZZ - Runtime Network Consistency Is Not Isolation Proof.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- 20-switch 4-ary fat tree, 100 k rules 75 k paths, 1/100 sampling, 1 sec polling, mean of ten runs; prose confirms timing. Exact excerpt: "PAZZ detects 50% of the faults in 40 seconds and all faults in 160 seconds" (§IV-D, printed p.11). As reported in the edition dated 2020-06; Original prototype evaluation. ^f1
- Fuzz traffic injected between ingress/egress pairs needed manual hop-by-hop localization. Exact excerpt: "took approx. 2-3 minutes after detection for manual localization" (§IV-D Localization Time, printed p.12). As reported in the edition dated 2020-06; Original prototype result. ^f2
- Timing plots exclude fuzzer execution; no total detection guarantee. Exact excerpt: "we excluded the Fuzzer execution time" (§IV-E, printed p.12). As reported in the edition dated 2020-06; Original methods clarification. ^f3

## Views

- Authors explicitly do not handle transient faults, rewriting or backup-rule checks (§VII). Hash collisions and differential treatment of tagged traffic are further limits. Consistency checking does not establish remediation or isolation. Source authors/organization: Shukla, Apoorv; Saidi, S. Jawad; Schmid, Stefan; Canini, Marco; Zinner, Thomas; Feldmann, Anja. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

PAZZ combines passive production-traffic tags and active fuzz probes to compare expected control-plane paths/rules with actual forwarding. Virtualized topologies with injected persistent faults show quicker detection than the chosen exhaustive baseline. Manual localization and omitted fuzzer time limit headline timings.

20-switch 4-ary fat tree, 100 k rules 75 k paths, 1/100 sampling, 1 sec polling, mean of ten runs; prose confirms timing. Fuzz traffic injected between ingress/egress pairs needed manual hop-by-hop localization.

## Methods and limits

Selected original methods, results and limitations; no replication. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://sands.kaust.edu.sa/papers/pazz.tnsm20.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.1109/TNSM.2019.2955790)
- [Other linked edition or publication record](https://arxiv.org/pdf/1904.08977)

The read manuscript title is "Towards Consistent SDNs: A Case for Network State Fuzzing". The DOI record uses "Toward"; arXiv 1904.08977 uses "Consistent SDNs through Network State Fuzzing". These identify versions of the same work, not three independent studies.

Minor title punctuation/capitalization or edition wording differs between the registry and read document; identity is corroborated by the identifier and authors.

## Reproduction

No redistribution restriction or reuse licence found in fetched author manuscript text; default freely published fulltext applies.
