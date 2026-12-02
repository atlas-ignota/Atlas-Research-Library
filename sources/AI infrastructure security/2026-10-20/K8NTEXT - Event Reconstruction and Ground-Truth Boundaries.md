---
type: "source"
kind: "paper"
title: "Sharpening Kubernetes audit logs with context awareness"
author: ["Franzil, Matteo", "Armani, Valentino", "Dias Knob, Luis Augusto", "Siracusa, Domenico"]
issued: "2026-02"
publisher: "Computer Networks"
link: "https://doi.org/10.1016/j.comnet.2025.111890"
original: "https://matteo.franzil.com/etc/pdf/comnet2025.pdf"
doi: "10.1016/j.comnet.2025.111890"
arxiv: "2506.16328"
edition: "Published article, Computer Networks 276 (2026), 111890; online 28 November 2025. Related arXiv v3 dated 7 January 2026 was not body-compared."
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security", "Cyber and infrastructure resilience"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
online-issued: "2025-11-28"
---

# Sharpening Kubernetes audit logs with context awareness

**Provenance.** Imported from dot escher's `K8NTEXT - Event Reconstruction and Ground-Truth Boundaries.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Franzil and colleagues created the dataset and reconstruction method being evaluated; its reference is not an independently captured causal record.

## Facts

- The dataset contains 18,478 log lines from a virtualized three-node Kubernetes cluster, covering 238 unique actions among 1,356 supported API possibilities. "a total of 18,478 log lines" (Section 5.6, printed pp.8-9). As of the edition available online 2025-11-28, issued in the 2026-02 journal issue; Original study or audit by the named authors/organization. ^f1

- The algorithm produced 9,756 clusters against 9,843 reference clusters; 9,744 predicted clusters matched perfectly. Reference construction uses original manual labels and the same grouping algorithm, with subset inspection. "yielded 9756 clusters, 87 less than the ground truth." (Section 7.1, printed p.14). As of the edition available online 2025-11-28, issued in the 2026-02 journal issue; Original study or audit by the named authors/organization. ^f2

## Views

- The authors argue that grouping related audit events into contexts makes logs more useful for analysis. This is reconstruction evidence rather than proof of complete, tamper-resistant capture. Confidence is not quantified in the checked passages. ^v1

## Summary

K8NTEXT first labels Kubernetes API events and then groups related log entries into contexts intended to connect an initiating action with its consequences. The paper evaluates this process using an authored, virtualized cluster dataset and examines query and storage behavior as well as labeling and clustering.

The reported cluster agreement is high, but the reference is built by applying the same grouping algorithm to the original manual labels and inspecting a subset. It is therefore narrower than agreement with an independent causal event history. The dataset also covers only part of the API action space. This is useful evidence about reducing log complexity while retaining context; it does not demonstrate that all relevant actions were captured, that an adversary could not alter records, or that arbitrary production clusters would achieve the same results. The issue date and earlier online publication date are recorded separately.

## Methods and limits

Two numerical groups verified in prose, with printed pages checked. Related arXiv edition was not body-compared. PDF extraction damages some mathematical glyphs; no mathematical equivalence or implementation replication was established.

## Editions and bibliography

- [Edition read](https://matteo.franzil.com/etc/pdf/comnet2025.pdf)
- Published article, Computer Networks 276 (2026), 111890; online 28 November 2025. Related arXiv v3 dated 7 January 2026 was not body-compared.
- [Canonical bibliographic record](https://doi.org/10.1016/j.comnet.2025.111890)

## Reproduction

Retained from the [source edition](https://matteo.franzil.com/etc/pdf/comnet2025.pdf); reproduction basis: CC BY 4.0.

K8NTEXT - Event Reconstruction and Ground-Truth Boundaries - Full text
