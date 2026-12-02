---
type: source
kind: paper
title: "No Forking Way: Detecting Cloning Attacks on Intel SGX Applications"
author: ["Briongos, Samira", "Karame, Ghassan", "Soriente, Claudio", "Wilde, Annika"]
issued: 2023-10-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2310.03002"
original: "https://arxiv.org/html/2310.03002v1"
doi: "10.48550/arXiv.2310.03002"
arxiv: "2310.03002"
edition: "arXiv:2310.03002v1; 26-page preprint, submitted October 4, 2023"
accessed: 2026-10-15
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model-weight copies, hosting custody and inventory completeness"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2310.03002v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/CloneBuster - Attested Identity Is Not Unique Instance.md"
---

# Attested identity is not unique instance

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Original v1; metadata, §§2–3, 4.1–4.2, 5, 7–8 and selected appendices read. Bibliographic helper verified the matching work.

## Who is behind it

NEC/Bochum researchers evaluate their own prototype; DFG/EU funding disclosed.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- SGX attestation certifies configuration; same-platform, same-binary clones lack "a mechanism to distinguish two such clones" (§2.2; original analysis, 2023). ^f1

- CloneBuster targets clones on "a single platform," not cross-cloud copies (§4.1; original design, 2023). ^f2

- BI-SGX tests report F1 reaching 0.999, "false positive rate of 0.0015" and false-negative rate 0.0004, with background noise and observation windows ≥64 (§7.2; original experiment, 2023). ^f3

- The timing-thread slowdown issue remains: "does not address such attack" (§5; original limitation, 2023). ^f4

## Summary and methods

Main prototype tests use one Xeon E-2176G; BI-SGX evaluation collects 10,000 executions per benign/attack setting. Scores are conditional, not fleet inventory accuracy. Hardware is trusted; dishonest cloud-provider CPU reporting and denial-of-service are excluded. Some interruption strategies remain unresolved; post-detection action is application-defined.

## Views

Analyst assessment: enclave authenticity, instance uniqueness, detection and enforced response require separate evidence. ^v1
