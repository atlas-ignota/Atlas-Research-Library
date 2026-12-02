---
type: "source"
kind: "paper"
title: "Trustworthy Whole-System Provenance for the Linux Kernel"
author: ["Bates, Adam","Tian, Dave (Jing)","Butler, Kevin R.B.","Moyer, Thomas"]
issued: 2015-08
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-bates.pdf"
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

# Trustworthy Whole-System Provenance for the Linux Kernel

## Provenance

Original source reached through the Escher scout draft dated 2026-10-16. This importer checked the selected quoted claims against the source; reading scope: Relevant metadata, quoted result passages and stated limits checked; figures and artifacts not independently audited.

[Read edition](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-bates.pdf). Other versions/routes of this work: [publisher / author copy](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-bates.pdf).

## Who is behind it

University of Florida (Bates, Tian, Butler); MIT Lincoln Laboratory (Moyer). NSF CNS-1118046, CNS-1254198, CNS-1445983. Lincoln portion sponsored by DoD Assistant Secretary for Research & Engineering under Air Force FA8721-05-C-0002.

## Facts

- Each provenance hook follows its corresponding LSM authorization hook, and checks authorization success before capture. Exact wording: "over 170 provenance hooks" (§3.4.1, printed p.323). As of 2015; original source. ^f1
- Placing provenance capture beneath authorization prevents recording failed access attempts. Exact wording: "unable to record failed access attempts" (§4, printed p.326). As of 2015; original source. ^f2
- Localhost iperf throughput was 4490 Mbps vanilla versus 482 Mbps with Provmon DSA commitment; measured using printk instrumentation. Exact wording: "average overhead per packet signature was 1.2 ms" (§6.4, printed p.331). As of 2015; original source. ^f3

## Views

- Bates et al.: They argue LPM inherits formal assurance of LSM complete mediation over controlled data types, while explicitly stating they did not independently formally verify LPM. (§4). Confidence not quantified. ^v1

## Summary

Linux Provenance Modules adds kernel hooks after authorization checks and authenticates cross-host evidence. The authors base their mediation argument on LSM while explicitly saying LPM was not independently formally verified. This placement also omits failed access attempts. Evaluation measures selected application overhead and the substantial cost of DSA network commitments. The stated architecture depends on trusted kernel capture, protected storage, SELinux controls and trusted-computing mechanisms.

## Key numbers

Over 170 hooks (^f1); DSA packet signing averages 1.2 ms and localhost throughput falls from 4,490 to 482 Mbps (§6.4; ^f3).

## Methods and limits

Kernel capture, SELinux MLS, secure boot/TPM attestation and authenticated channels assumed for stated guarantees. Authors' own evaluation. §6.1 prose confirms five repeated macrobenchmark trials and 2.7% compilation overhead. Prose numbers checked; table screenshots and artifacts not checked.
