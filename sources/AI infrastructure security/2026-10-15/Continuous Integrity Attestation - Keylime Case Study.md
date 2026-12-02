---
type: "source"
kind: "paper"
title: "Towards Continuous Integrity Attestation and Its Challenges in Practice: A Case Study of Keylime"
author: ["Ruffin, Margie","Wang, Chenkai","Almasi, Gheorghe","Adebayo, Abdulhamid","Franke, Hubertus","Wang, Gang"]
issued: "2025-06-23"
publisher: "2025 55th Annual IEEE/IFIP International Conference on Dependable Systems and Networks (DSN)"
container-title: "2025 55th Annual IEEE/IFIP International Conference on Dependable Systems and Networks"
page: "256-265"
doi: "10.1109/dsn64029.2025.00036"
isbn: "9798331512019"
link: "https://doi.org/10.1109/DSN64029.2025.00036"
edition: "Ten-page author edition; DSN 2025 publication identity"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition-url: "https://nicholas.wang/keylime-dsn25.pdf"
license: "https://doi.org/10.15223/policy-029"
---

# Towards Continuous Integrity Attestation and Its Challenges in Practice: A Case Study of Keylime

**Provenance.** Imported from Escher’s dot draft (Keylime - Authentic Measurements and Incomplete Detection Coverage.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f3 against the [primary source](https://nicholas.wang/keylime-dsn25.pdf); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

UIUC/IBM authors; IBM/NSF-supported, evaluating their proposed improvement.

## Facts

- Dynamic-policy experiments covered "36 updates" over a reported 66 days: no false alerts during normal post-update operation, but one operator configuration mistake stopped attestation during an update (§III-D). As of 2026-10-15; original source account/analysis. ^f1
- All "8 attack samples" were detected in baseline execution, but all adaptive variants escaped detection under the studied policy (§IV, Table II). As of 2026-10-15; original source account/analysis. ^f2
- The mitigation column's 7/8 detectability, with reboot/fresh-attestation qualifications, represents "theoretically possible outcomes"; policy/configuration changes were tested, but proposed Keylime/IMA implementation changes were not (§IV-C). As of 2026-10-15; original source account/analysis. ^f3

## Views

Authors recommend known-file compliance checking, not general intrusion detection (§V). The update experiment supports that narrower role; authentic TPM evidence does not establish complete measurement coverage. ^v1

## Summary

The authors reduce update-driven Keylime false positives by synchronizing system updates with a local package mirror and refreshed attestation policy. They also demonstrate eight adaptive attack variants escaping their tested policy and distinguish tested configuration fixes from largely hypothetical implementation changes, illustrating that authentic TPM measurements alone do not ensure complete executable coverage.

## Key numbers

Reported 66 days and 36 updates (§III-D; f1); eight adaptive variants evade, while 7/8 mitigation outcomes are theoretical and qualified (§IV; f2–f3).

## Methods and limits

2024 Ubuntu 22.04 VM experiments using a non-production IBM policy. Exact Keylime build unreported; cited 7.11.0 documentation is not an installed-version pin. Samples targeted executable-file changes; selection stopped after eight yielded no new failure types. No production incident or current-version assessment.
