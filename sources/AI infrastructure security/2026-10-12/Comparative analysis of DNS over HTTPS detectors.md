---
type: source
kind: paper
title: "Comparative analysis of DNS over HTTPS detectors"
author: ["Jerabek, Kamil","Hynek, Karel","Rysavy, Ondrej"]
issued: 2024-06
publisher: "Computer Networks"
link: "http://dx.doi.org/10.1016/j.comnet.2024.110452"
doi: "10.1016/j.comnet.2024.110452"
license: "CC BY 4.0"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Comparative analysis of DNS over HTTPS detectors

**Provenance.** [Open university PDF](https://dspace.vut.cz/server/api/core/bitstreams/e891d0e1-7452-4a55-b16a-910c5dc7b864/content), especially methodology, Table 4 and conclusions; DOI/online date on p.1. `bib` (2026-10-12) gives the June 2024 issue date (vol. 247, article 110452); the note's earlier date, 27 April 2024, was the online date. The CC BY 4.0 licence is kept; `bib` printed Elsevier's text-mining licence URL.

**Who is behind it.** Brno University and CESNET researchers; replication includes their own prior approach.

## Facts

- Real-world DoH flows excluded before classification: 28.0%, 50.9%, 17.4% and 97.1% across the four feature pipelines (Table 4, p.6): "Such filtering results in a false-negative classification of the filtered DoH flows." Original 2024 experiment. ^f1

## Views

- Authors favor ML-generated resolver blocklists alongside classification, while retaining a private-resolver/short-flow caveat (§9). ^v1

## Summary

Classified-flow scores can conceal a large missing population. Seven recreated proposals were tested for deployment transfer and longevity, not merely on their original datasets. DoH presence and malicious exfiltration are separate labels; recognizing an encrypted DNS session does not establish its payload or close the path.

## Key numbers

- Seven proposals; six experiments; five-week follow-up (Abstract); exclusion percentages in f1.

## Methods and limits

Generated and real-world captures; omitted-flow denominators explicitly assessed. No agent containment or adaptive tunnel-payload validation.
