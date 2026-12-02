---
type: "source"
kind: "paper"
title: "An Empirical Study on Reproducible Packaging in Open-Source Ecosystems"
author: ["Benedetti, Giacomo","Solarin, Oreofe","Miller, Courtney","Tystahl, Greg","Enck, William","Kästner, Christian","Kapravelos, Alexandros","Merlo, Alessio","Verderame, Luca"]
issued: "2025-04-26"
publisher: "2025 IEEE/ACM 47th International Conference on Software Engineering (ICSE)"
link: "http://dx.doi.org/10.1109/ICSE55347.2025.00136"
doi: "10.1109/icse55347.2025.00136"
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

# An Empirical Study on Reproducible Packaging in Open-Source Ecosystems

**Provenance.** Imported from dot escher's Reproducible Packaging - Repeatable Builds Are Not Release Verification.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- 4000 successfully buildable packages per ecosystem tested with fixed infrastructure and varied selected conditions; failed packages replaced. Exact excerpt: "tested using reprotest on the same machine" (§III-C, PDF p.6). As reported in the edition dated 2025-04-26; Original experiment. ^f1
- Configuration changes increase those rates; PyPI tooling 12.2% to 98%. These values are explicitly stated in prose, not inferred from figure. Exact excerpt: "Maven and RubyGems increase from 2.1% to 92.6% and from 0% to 97.1%" (§IV-B, PDF p.7). As reported in the edition dated 2025-04-26; Original tested configuration/tool changes. ^f2
- Repeated local builds are not release verification; source revision and toolchain differences outside scope. Exact excerpt: "We explicitly do not compare the compiled artifact with the artifact uploaded to the package manager" (§III-C, PDF p.6). As reported in the edition dated 2025-04-26; Original scope statement. ^f3

## Views

- Authors recommend default deterministic tooling and buildinfo availability; fixed infrastructure, discarded failures and no registry-release matching limit inference. Source authors/organization: Benedetti, Giacomo; Solarin, Oreofe; Miller, Courtney; Tystahl, Greg; Enck, William; Kästner, Christian; Kapravelos, Alexandros; Merlo, Alessio; Verderame, Luca. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

A random buildable-package sample across six ecosystems examines how packaging tools introduce nondeterminism. Maven, PyPI, RubyGems improve markedly through configurations or small tooling patches; Go has no distributed package artifacts in this sense. Same-machine tests identify package-manager sources of variation, not independent reconstruction of published releases.

4000 successfully buildable packages per ecosystem tested with fixed infrastructure and varied selected conditions; failed packages replaced. Configuration changes increase those rates; PyPI tooling 12.2% to 98%. These values are explicitly stated in prose, not inferred from figure.

## Methods and limits

Selected original methods, results and limitations; no replication. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://www.cs.cmu.edu/~ckaestne/pdf/icse25_rb.pdf)
- [Other linked edition or publication record](http://dx.doi.org/10.1109/ICSE55347.2025.00136)

## Reproduction

No redistribution restriction, copyright notice or reuse licence found in fetched author PDF; default freely published fulltext applies.

Reproducible Packaging - Repeatable Builds Are Not Release Verification - Full text
