---
type: "source"
kind: "paper"
title: "Rollbaccine: Herd Immunity against Storage Rollback Attacks in TEEs"
author: ["Chu, David C. Y.","Balasubramanian, Aditya","Bao, Dee","Crooks, Natacha","Howard, Heidi","Katahanas, Lucky E.","Ponnapalli, Soujanya"]
issued: 2026-04-02
publisher: "Proceedings of the ACM on Management of Data"
link: "http://dx.doi.org/10.1145/3786693"
doi: "10.1145/3786693"
arxiv: "2505.04014"
accessed: 2026-10-16
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# Rollbaccine: Herd Immunity against Storage Rollback Attacks in TEEs

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited. Evidence is arXiv v3 technical report dated 2026-01-05; the ACM final was not read. DOI title markup was normalized against the original. The manuscript’s Lucky E. Katahanas byline supplements the abbreviated helper author field.

[Read edition](https://arxiv.org/html/2505.04014v3). Other versions/routes of this work: [DOI / publisher](https://doi.org/10.1145/3786693); [arXiv](https://arxiv.org/html/2505.04014v3); [arXiv](https://arxiv.org/abs/2505.04014).

## Who is behind it

Byline: Berkeley (Chu, Balasubramanian, Bao, Crooks, Ponnapalli), Microsoft Azure Research (Howard), unaffiliated (Katahanas). Acknowledgments list gifts from AMD, Anyscale, Google, IBM, Intel, Microsoft, MBZUAI, Samsung SDS, Uber, VMware, Ripple.

## Facts

- Default N=f+1 is live only in the absence of failures and requires recovery after failure. Exact wording: "explicit recovery to recoup liveness" (§5). As of 2026-01-05; original source. ^f1
- Varmail throughput is reduced 71% and latency increased 2.7× relative to Unreplicated; selected other workloads have at most 19% overhead. Exact wording: "reducing throughput by 71" (§7.1, (percent signs follow number in extracted HTML)). As of 2026-01-05; original source. ^f2
- Authors explicitly exclude fixing preexisting application vulnerabilities from their guarantee. Exact wording: "rollback resistance should not be equated with application correctness" (§2.3). As of 2026-01-05; original source. ^f3

## Views

- Chu et al.: They believe low overhead and generality permit transparent integration into cloud storage systems with minimal effort. (§9). Confidence not quantified. ^v1

## Summary

Rollbaccine replicates protected storage state to resist rollback while retaining a normal block-device interface. Its default replication choice reduces resource cost but requires explicit recovery after failure. The authors distinguish storage rollback resistance from application correctness. Evaluation compares filesystems and applications, including a Varmail result with substantially greater overhead than other selected workloads. The read technical report uses trusted execution and surviving replicas and reports a proof sketch rather than implementation verification.

## Key numbers

Default N=f+1 (^f1); Varmail throughput reduction 71%, latency 2.7 times the unreplicated baseline (§7.1; ^f2).

## Methods and limits

Azure DC16ads_v5 machines with AMD SEV-SNP; cross-cloud GCP backup configuration. Source is authors' own design/evaluation. §7.4 prose confirms 577 ext4 tests, around 395s disk verification, excluding startup and 11s hash transfer. §7.3 prose confirms maximum 433% persisted-write latency overhead. No artifact execution or figures checked here.
