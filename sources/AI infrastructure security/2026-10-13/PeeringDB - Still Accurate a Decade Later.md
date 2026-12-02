---
type: source
kind: paper
title: "PeeringDB: Still Accurate a Decade Later?"
author: ["Anghel, Radu", "Gañán, Carlos", "Zhauniarovich, Yury"]
issued: 2026-03-23
publisher: "Proceedings of the 41st ACM/SIGAPP Symposium on Applied Computing"
link: "http://dx.doi.org/10.1145/3748522.3779749"
doi: "10.1145/3748522.3779749"
accessed: 2026-10-13
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: proceedings-article
oa-url: "https://doi.org/10.1145/3748522.3779749"
oa-version: "publishedVersion"
---

# PeeringDB: Still Accurate a Decade Later?

**Provenance.** Primary accuracy study; read [university-hosted PDF](https://repository.tudelft.nl/file/File_ecd35dd8-e470-415e-b130-72229a697ea9?preview=1), methods, relevant tables and conclusion. Identifier verification completed with the DOI helper on 2026-10-13; it returned `retracted: false`.

**Who is behind it.** TU Delft researchers studying self-reported network data. The evaluation is independent of PeeringDB's operators; no funding statement was located in the sections read.

## Facts

- January 17, 2025 snapshot contained 31,666 ASNs (§3, PDF p. 4): "31,666 ASNs". Original measurement. ^f1
- 241 entries were reserved or available in NRO records (§4.1, PDF p. 6): "241 ASNs". Original registry comparison; not 241 unreachable operators. ^f2
- 9,050 entries, 28.58%, supplied no network type (Table 2, PDF p. 6): "28.58%". Original field-completeness measurement. ^f3

## Views

- Authors recommend independent validation for presently unverifiable fields, including "facility existence" (Conclusion, PDF p. 10). They did not measure that field's accuracy. ^v1

## Summary

The study evaluates selected PeeringDB network fields against resource assignments, network classifications and observed routing. It finds stale or incomplete records and disagreements between self-reported classifications and comparison sources. The evaluation is field-specific: it does not test whether listed facility locations are correct, contacts answer or private connections exist.

This is a reason to treat PeeringDB as an evidence source with individual verification requirements. Its records can help identify candidate networks and interconnection sites, but reliability in one measured field should not be transferred to another. An assignment-status check says something about an ASN's registration; it does not establish who controls a workload in a building. Likewise, a network-type label does not prove the operator's current business or contractual role.

The paper identifies facility existence as an unresolved validation problem. That is especially relevant to plans for a rapid facility-dependency assessment: a useful candidate record still needs a matching facility identity, dated location evidence and confirmed operational relationship. The reported stale-ASN and missing-type counts quantify concrete data-quality issues in a dated snapshot, but they cannot be used as an overall facility-contact failure rate. A benchmark of those unmeasured fields would add evidence rather than merely reusing this paper's percentages.

## Key numbers

f1–f3: snapshot denominator 31,666 ASNs; 241 assignment-status mismatches; 9,050 missing network types.

## Methods and limits

Comparisons use NRO Delegated, ASdb/IPinfo, RIPE RIS and CAIDA. Comparator disagreement is not universal ground truth; contacts and physical connections untested.

## Versions

SAC 2026, pp. 1253–1262; [university record](https://repository.tudelft.nl/record/uuid:1e70871e-639a-4a1e-8cd3-32248c9b592e) and its PDF are the same work. The actual paper's CC BY 4.0 notice qualifies the repository cover's generic restriction.
