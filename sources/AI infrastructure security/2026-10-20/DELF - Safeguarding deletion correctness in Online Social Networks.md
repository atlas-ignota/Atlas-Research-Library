---
type: "source"
kind: "paper"
title: "DELF: Safeguarding deletion correctness in Online Social Networks"
author: ["Cohn-Gordon, Katriel","Damaskinos, Georgios","Neto, Divino","Cordova, Joshi","Reitz, Benoît","Strahs, Benjamin","Obenshain, Daniel","Pearce, Paul","Papagiannis, Ioannis"]
issued: "2020-08"
publisher: "USENIX Association; 29th USENIX Security Symposium"
link: "https://www.usenix.org/system/files/sec20-cohn-gordon.pdf"
edition: "Published USENIX Security 2020 proceedings, pp. 1057–1074; ISBN 978-1-939133-17-5"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# DELF: Safeguarding deletion correctness in Online Social Networks

**Provenance.** Imported from dot escher's DELF - Safeguarding deletion correctness in Online Social Networks.md. A delegated reader checked the original and at least two factual claim groups; root re-read the quoted source passages before writing this note. Reading scope: Selected primary-source passages described below and whole extracted text scanned for rights. No experiments or replication. Import qualifications: Original extracted text uses 3266/4000 without commas; checked matching numeric groups. Omit 21-incident and two-year restoration details not rechecked here.

**Who is behind it.** Facebook-affiliated engineers and researchers, with EPFL/GeorgiaTech affiliations, report their own deployed deletion framework and developer behavior; independent validation and funding not checked.

## Facts

- May 2018–April 2019 production validation detected 3266 omissions of edge-type deletion handling. Exact excerpt: "detected 3266 instances where developers omitted handling deletion of an edge type" (Section 6.1, Developer Omissions). As of May 2018–April 2019; Original author report or experiment; not independently replicated. ^f1
- Reported dynamic-validation precision 95.0% and recall 74.8% use developer annotations as ground truth, with 2000 shallow and 2000 deep edge types sampled. Exact excerpt: "dynamic validation of edge types achieves 95.0% precision at 74.8% recall" (Introduction; Section 6.2 dynamic-validation sampling passage). As of 2020; Original author report or experiment; not independently replicated. ^f2
- The threat model excludes malicious developers. Exact excerpt: "Malicious developers are outside the scope of this work." (Section 2.5, Threat Model, p.1060). As of 2020; Original author report or experiment; not independently replicated. ^f3
- Deleted data may persist in backups for up to 90 days after ordinary product deletion; completion does not mean immediate backup erasure. Exact excerpt: "persist in backups for up to 90 days" (Section 2.4, deletion policy across p.1059–1060). As of 2020; Original author report or experiment; not independently replicated. ^f4

## Views

- DELF authors: Unassisted deletion implementation is unsustainable in complex online social networks. Reasoning: Declarative annotations, static/dynamic checks and restoration logs address benign developer omissions and incorrect cascading deletes. Confidence/limits: Not quantified. ^v1

## Summary

DELF centralizes deletion semantics in annotations and checks that developers specify and execute the intended deletion behavior. Its Facebook deployment found 3266 omitted edge-type handlers during May 2018–April 2019. The reported 95.0% precision and 74.8% recall compare heuristics against developer-provided annotations on equally sampled deep/shallow edge types, so the ground truth is not independent forensic validation. The system includes restoration and delayed backup expiry. It addresses developer mistakes and expressly excludes malicious developers. The evidence supports deletion coverage and recovery practices within the stated stores and policies, not all-copy physical erasure or honesty of a hostile model custodian.

## Key numbers

- May 2018–April 2019 production validation detected 3266 omissions of edge-type deletion handling. (Section 6.1, Developer Omissions).
- Reported dynamic-validation precision 95.0% and recall 74.8% use developer annotations as ground truth, with 2000 shallow and 2000 deep edge types sampled. (Introduction; Section 6.2 dynamic-validation sampling passage).
- Deleted data may persist in backups for up to 90 days after ordinary product deletion; completion does not mean immediate backup erasure. (Section 2.4, deletion policy across p.1059–1060).

## Methods and limits

Selected abstract/introduction, Section 2.4–2.5 and Section 6.1–6.2 prose. No artifacts, restoration experiments, page-image tables or independent annotations checked.
