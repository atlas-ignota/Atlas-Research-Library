---
type: "source"
kind: "paper"
title: "HardLog: Practical Tamper-Proof System Auditing Using a Novel Audit Device"
author: ["Ahmad, Adil","Lee, Sangho","Peinado, Marcus"]
issued: 2022-05
publisher: "43rd IEEE Symposium on Security and Privacy (Oakland 2022)"
link: "https://www.microsoft.com/en-us/research/publication/hardlog-practical-tamper-proof-system-auditing-using-a-novel-audit-device/"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# HardLog: Practical Tamper-Proof System Auditing Using a Novel Audit Device

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Abstract, selected design/threat-model/protection/evaluation passages, acknowledgments and metadata.

[Read edition](https://www.microsoft.com/en-us/research/wp-content/uploads/2022/04/hardlog-sp22.pdf). Other versions/routes of this work: [publisher / author copy](https://www.microsoft.com/en-us/research/publication/hardlog-practical-tamper-proof-system-auditing-using-a-novel-audit-device/); [publisher / author copy](https://www.microsoft.com/en-us/research/wp-content/uploads/2022/04/hardlog-sp22.pdf).

## Who is behind it

Adil Ahmad: Purdue; Sangho Lee and Marcus Peinado: Microsoft Research. Ahmad's work was done as a Microsoft Research intern. Acknowledgment thanks reviewers; no grant/funding statement found in inspected acknowledgment. Authors evaluate their own device and Linux reference implementation.

## Facts

- For a critical event, the logger waits until its entry and all buffered noncritical entries have reached the audit device. Device memory is acknowledged before asynchronous persistent storage flush. Exact wording: "before the event is allowed" (§VI-C, printed pp.6–7). As of 2022; original design. ^f1
- The 1 MB HOSTBUF observed maximum was less than 15 ms; a 10 MB buffer reached 83 ms. Authors repeated the stress experiment 1,000 times per buffer. Exact wording: "less than 15 ms" (§VIII-B, printed p.11). As of 2022; original measurement; values checked in prose. ^f2
- Authors report geometric-mean overhead across eight evaluated application programs. Exact wording: "6.3%" (§IX-D, printed p.13; introduction). As of 2022; original application benchmarking. ^f3

## Views

- Ahmad, Lee and Peinado: Argue criticality-aware synchronous and bounded asynchronous protection can preserve useful pre-compromise attack traces with modest overhead. Reason: Critical events are protected before execution; other log entries have a small bounded protection window. (Abstract; §IV; conclusion). Confidence not quantified. ^v1

## Summary

HardLog moves protected audit entries to a dedicated external audit device. Critical events wait until their entries and buffered noncritical entries reach device memory; persistence to the device’s storage proceeds asynchronously. Noncritical events receive a bounded delay under the prototype’s scheduling and isolation assumptions. The authors measure that window under buffer stress and evaluate application overhead. Their model trusts initial host capture and device hardware/software, excludes post-compromise log trust and physical attacks, and depends on controlled resource use.

## Key numbers

1 MB host buffer: maximum observed noncritical delay below 15 ms; 10 MB: 83 ms (§VIII-B; ^f2). Eight applications: 6.3% geometric-mean overhead (§IX-D; ^f3).

## Methods and limits

Real-time scheduling/cache isolation and controlled resource use underpin bounded protection; trusted initial OS and uncompromised external device assumed. Excludes post-compromise log trust and physical attacks. No independent reproduction.
