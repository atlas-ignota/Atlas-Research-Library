---
type: source
kind: paper
title: "Continuous Intrusion: Characterizing the Security of Continuous Integration Services"
author: ["Gu, Yacong", "Ying, Lingyun", "Chai, Huajun", "Qiao, Chu", "Duan, Haixin", "Gao, Xing"]
issued: 2023-05
publisher: "2023 IEEE Symposium on Security and Privacy (SP)"
link: "http://dx.doi.org/10.1109/SP46215.2023.10179471"
doi: "10.1109/sp46215.2023.10179471"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
license: "https://doi.org/10.15223/policy-009"
csl-type: proceedings-article
bib-checked: 2026-10-13
---

# Continuous Intrusion: Characterizing the Security of Continuous Integration Services

**Provenance.** [Author PDF](https://xgao-work.github.io/paper/sp2023_2.pdf), especially token analysis and §6.4. DOI supplied by proceedings record read by parallel researcher; Codex cannot run bib.

**Who is behind it.** QI-ANXIN, Delaware and Tsinghua researchers; NSFC/NSF support stated in the acknowledgment read by the parallel researcher.

## Facts

- CircleCI restricted artifact credentials to the current task: "current CI task" (§6.4, PDF p.12); approximately 15-minute validity still allowed post-task tampering. Original study configuration, 2022–23. ^f1
- TeamCity fixed "Content-MD5" in presigned uploads; alteration made "verification of the AWS server" fail (§6.4, PDF p.12). Original 2023 attack/control comparison. ^f2

## Views

- Authors recommend WORM storage, immediate token expiry and trust-separated execution (§7.1); prescriptions rather than tested closure. ^v1

## Summary

Artifact permissions have distinct object, content and lifetime boundaries. TravisCI's shared long-lived credentials exposed other runs; Jenkins URLs remained usable for one hour. TeamCity's digest binding prevented replacement through a stolen upload URL. That result does not establish safe initial contents, collision-proof integrity, or absence of a legitimate output channel.

## Key numbers

- CircleCI approximately 15 minutes; Jenkins one hour (§6.4; Table 4); see f1.

## Methods and limits

Researchers' own accounts/repositories or local services; repository exposure estimates are not successful third-party intrusions. Historical implementations.
