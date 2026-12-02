---
type: "source"
kind: "paper"
title: "Causes and Canonicalization of Unreproducible Builds in Java"
author: ["Sharma, Aman","Baudry, Benoit","Monperrus, Martin"]
issued: "2025-04-30"
publisher: "arXiv"
link: "http://arxiv.org/abs/2504.21679"
doi: "10.1109/tse.2025.3627891"
arxiv: "2504.21679v3"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Causes and Canonicalization of Unreproducible Builds in Java

**Provenance.** Imported from dot escher's Java Build Canonicalization - Matching Normalized Artifacts Is Not Benignness.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- Pinned OSS-Rebuild canonicalizes 1205 of 12803 unreproducible artifact pairs 9.41%; Chains-Rebuild 3405/12803=26.60%; prose independently confirms table. Exact excerpt: "The first column is the name of the tool and its commit hash" (Introduction; §4.1; Table3). As reported in the edition dated 2025-04-30; Original comparison using authors' dataset and prototype. ^f1
- Reference Maven Central and own-rebuild pairs constitute the dataset; not benignness or security validation. Exact excerpt: "It also contains the reference and rebuild artifact pair of all 12,803 unreproducible artifacts." (§3 dataset collection). As reported in the edition dated 2025-04-30; Original dataset. ^f2

## Views

- Authors recommend canonicalization as a promising mitigation. Bytecode changes, control flow, embedded data and optimization remain limitations; matches after normalization do not establish harmless source. Source authors/organization: Sharma, Aman; Baudry, Benoit; Monperrus, Martin. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A large Java study develops a taxonomy of unreproducibility and tests artifact and bytecode canonicalization. Normalizing metadata differences improves matching but leaves most sampled unreproducible artifacts unresolved. Main prose says 9.41% while introduction contribution sentence says 9.48%; retain numerators and Table 3 figure, flag internal discrepancy if quoting headline.

Pinned OSS-Rebuild canonicalizes 1205 of 12803 unreproducible artifact pairs 9.41%; Chains-Rebuild 3405/12803=26.60%; prose independently confirms table. Reference Maven Central and own-rebuild pairs constitute the dataset; not benignness or security validation.

## Methods and limits

Selected original methods, results and limitations; no replication. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2504.21679v3)
- [Other linked edition or publication record](http://arxiv.org/abs/2504.21679)

Read edition: 2504.21679 v 3, 29 Oct 2025.

## Reproduction

Exact HTML infobox: License: arXiv.org perpetual non-exclusive license. No additional restrictive notice found in article text. Under user's freely published default this alone does NOT make fulltext unavailable.

Java Build Canonicalization - Matching Normalized Artifacts Is Not Benignness - Full text
