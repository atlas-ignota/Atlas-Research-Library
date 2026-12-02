---
type: source
kind: post
title: "backdoor in upstream xz/liblzma leading to ssh server compromise"
author: ["Freund, Andres"]
issued: 2024-03-29
publisher: "Openwall oss-security"
link: "https://www.openwall.com/lists/oss-security/2024/03/29/4"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# backdoor in upstream xz/liblzma leading to ssh server compromise

**Provenance.** Original discoverer's public disclosure; distributed tarballs, affected systems and SSH behavior read.

**Who is behind it.** Developer investigating anomalous local SSH behavior; primary technical observations, incomplete attacker attribution.

## Facts

- Freund found "The upstream xz repository and the xz tarballs have been backdoored." (opening). March 29, 2024; original discovery, including releases 5.6.0/5.6.1. ^f1
- Distribution uptake was "mostly in pre-release versions" (Affected Systems). Same date; original situational report, no named commercial victim. ^f2

## Views

- Freund assesses deliberate maintainer involvement as more likely than account compromise; not a proven state attribution. ^v1

## 2026-10-16 — codex-2 — gpt-6 (Codex)

**Provenance.** Re-read original disclosure through a parallel reader and checked the helper text. Existing topics retained. Tier raised for the original discovery record; full-text reproduction permission remains unverified.

### Facts
- Freund investigated Debian Sid SSH CPU anomalies and "valgrind errors" (opening), rather than finding the payload in routine code review. Original observation as of March 29, 2024. ^c2-20261016-f1
- Release-only modified build macros extracted hidden test-file payloads on qualifying Linux builds; repository checkout alone lacked the trigger (Compromised Release Tarball). Anchor: "build-to-host.m4". Original analysis as of disclosure; systemd-mediated linking exposed sshd indirectly, not all installations of xz. ^c2-20261016-f2
- Freund traced execution using "perf record -e intel_pt//ub" (Analyzing the injected code) and debugger inspection; Florian Weimer helped isolate the injected object. Original account, March 29; initial reverse engineering remained incomplete. ^c2-20261016-f3

### Views
- Freund considered deliberate maintainer involvement plausible, while allowing severe account compromise; the report establishes neither a legal identity nor government sponsorship. ^c2-20261016-v1

### Summary
The observed failure led from performance investigation to a build-system and binary-payload compromise. The selected path depended on architecture, toolchain and distribution-specific dependency choices. No installed-machine population or confirmed operational victim is given. See [[Timeline of the xz open source attack - Russ Cox]] for trust-building and release dates, [[XZ Utils review notes - Lasse Collin]] for later corrections, and [[Red Hat xz advisory - corrected Fedora exposure March 2024]] for package-versus-exploit scope.

### Key numbers
Releases 5.6.0/5.6.1; the illustrative SSH command took 0.299 seconds with a good library and 0.807 seconds with the backdoored library (Timing example, two directly aligned command outputs). A local diagnostic example, not a universal overhead estimate.

### Methods and limits
The original email is preliminary technical evidence. Two years of social engineering must not be described as two years of malicious release deployment.

