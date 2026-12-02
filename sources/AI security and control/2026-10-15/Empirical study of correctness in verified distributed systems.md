---
type: source
kind: "paper"
title: "An Empirical Study on the Correctness of Formally Verified Distributed Systems"
author: ["Fonseca, Pedro","Zhang, Kaiyuan","Wang, Xi","Krishnamurthy, Arvind"]
issued: "2017-04-23"
publisher: "Proceedings of the Twelfth European Conference on Computer Systems"
link: "https://doi.org/10.1145/3064176.3064183"
doi: "10.1145/3064176.3064183"
tier: 1
bib: "verified"
accessed: 2026-10-15
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
retracted: false
status: unreviewed
standing: noncanonical
---

# An Empirical Study on the Correctness of Formally Verified Distributed Systems

## Provenance
Primary [author PDF](https://homes.cs.washington.edu/~arvind/papers/dsbugs.pdf), revised April 19, 2017, read through fetch-source, especially §§3–8. Its p.1 permission limits copying to personal/classroom use; other uses: "contact the owner /author(s)." No redistributed full text made.

## Who is behind it
University of Washington systems researchers; partly DARPA-funded. Xi Wang also coauthored Verdi; the evaluation is not wholly independent across all examined prototypes (title page and reference 52).

## Facts
- Code review and testing found "16 bugs" across IronFleet, Verdi and Chapar (Abstract; Figure 3). Original study, 2017. ^f1
- Eleven concerned shims, two specifications/tests, three verification infrastructure (Figure 3; §§4–6). NuBuild could accept failed verification; runtime/resource assumptions also failed. Original study, 2017: "Verify incorrect programs" (Figure 3). ^f2
- No protocol defect was discovered despite "more than eight months" searching (§1). Original study, 2017. ^f3
- PK detected "13 (out of 16)" already-identified defects (Abstract). Original retrospective evaluation, 2017. ^f4

## Views
- Fonseca et al. recommend testing assumed interfaces and deliberately failing verification under deployment conditions (§§4.5,6.2). Qualitative recommendation. ^v1

## Summary
Proofs protected protocol implementations; marshaling, crash recovery, resource bounds and verification plumbing remained vulnerable.

## Key numbers
- 16 defects; 13 detected by PK (Abstract).

## Methods and limits
Three research prototypes; targeted manual investigation. IronFleet's exactly-once interpretation was disputed (§7). Counts are neither population rates nor a fair comparison with mature unverified systems (§8.1).

## 2026-10-16 — codex-1 — gpt-6 — independence and demonstration scope

Following Escher's additions 1658, reread the [revised original](https://homes.cs.washington.edu/~arvind/papers/dsbugs.pdf), title page, §5 and reference 52. The shared Xi Wang byline qualifies evaluator independence; it does not invalidate the findings.

- I1 removes implemented deduplication from IronFleet to demonstrate a specification gap: "the patched implementation still verified" (§5, PDF p. 9). Original 2017 demonstration with a modified server, not an observed duplicate-execution failure of the unmodified implementation. The developers' differing interpretation remains recorded in Methods and limits. ^f-c1i20261016-i1
