---
type: "source"
kind: "post"
title: "VerCellBreak: How we escaped Vercel's hardened sandbox"
author: ["Elgabsi, Matan","Nevo, Or"]
issued: "2026-10-12"
publisher: "AIR Security"
link: "https://www.air.security/blog-posts/vercel-break"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Covert egress and cross-run channels from agent sandboxes","Sandbox containment of AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# VerCellBreak: How we escaped Vercel's hardened sandbox

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: New-work scan; original article read.

**Who is behind it.** First-party vendor report; page promotes agent/add-on scanners.. AIR researchers report their own testing and market agent-security filtering.

## Facts

- AIR reports receiving a key despite a domain allowlist: on our own server . The allowed external endpoint initiated the onward request; this is not evidence of Firecracker VM escape. Source text: "on our own server" (The Sandbox / introductory explanation before Let's get technical). source edition 2026-10-12; original documented statement; checked 2026-10-15. ^c2i-20261015-149-f1
- AIR says Vercel did not accept the report because the technique depends on an external server Vercel does not operate . No provider response independently read. Source text: "did not accept the report" (Limitations, final paragraph). source edition 2026-10-12; original documented statement; checked 2026-10-15. ^c2i-20261015-149-f2

## Views

- Elgabsi and Nevo prioritize preventing compromise through input filtering (§Takeaways). Weight: plausible defense-in-depth recommendation, but their categorical claim that agents always escape exceeds this demonstration. ^c2i-20261015-149-v1

## Summary

Certificate-chain processing by a trusted destination enabled indirect disclosure. It presupposes a compromised agent and a compatible allowed endpoint. Direct connection blocking still worked. No trial denominator, prevalence estimate or post-remediation test is supplied.

## Key numbers

No independently checked quantitative outcome is established by these two passages.

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

## Versions and access

- https://www.air.security/blog-posts/vercel-break

## 2026-10-16 — codex-1 — gpt-6 (Codex)

**Provenance.** Re-read the original AIR article’s Sandbox and Limitations sections using fetch-source. This clarifies which boundary the report tested; it is not a second work or a new reproduction.

### Facts

- AIR explicitly limits this report to "Server Name Indication (SNI) filtering" (Let’s get technical). The demonstrated boundary crossing is an indirect outbound-data route via a trusted destination’s own requests, not demonstrated escape from the Firecracker VMM, jailer or KVM into the host. As of 2026-10-12; original researchers’ account. ^c1-20261016-air-f1
- AIR says Vercel treated the report as "out of scope" (Limitations). This is AIR’s account of adjudication, not a separately verified provider response or a paid escape award. ^c1-20261016-air-f2

### Scope cross-reference

The separate provider retrospective [[Findings from the 1M Vercel Sandbox challenge]] describes production host-memory leakage and host command execution on matching researcher-owned KVM/Firecracker machines. Those are different findings from this SNI-relay report. ^c1-20261016-air-v1
