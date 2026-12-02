---
type: source
kind: dataset
title: "containerd Security Advisories"
author: ["containerd maintainers"]
publisher: "containerd / GitHub"
link: "https://github.com/containerd/containerd/security/advisories"
accessed: 2026-10-16
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# containerd Security Advisories

## Provenance

All 33 public repository advisories retrieved through GitHub’s security-advisories API and saved in the lane run folder. Read all summaries and selected Impact/Patches sections (2020-15257, 2022-23648, 2025-47290, 2026-53488/53492/95837). Index HTML alone was paginated and insufficient.

## Who is behind it

Project-maintainer disclosures, often crediting external researchers. Primary for affected/fixed releases and stated prerequisites; not independent validation of exploit reliability or production patch uptake.

## Facts

- A 2020 shim vulnerability required root and sharing the shim’s network namespace; restarted containers were required even after updating. Exact source text: "running containers will continue to be vulnerable even after an upgrade" (CVE-2020-15257, Patches). As of 2026-10-16; original source statement, not independently reproduced. ^f1

- The 2022 malicious-image volume flaw exposes read-only host files rather than by itself demonstrating host code execution. Exact source text: "read-only copies of arbitrary files and directories on the host" (CVE-2022-23648, Impact). As of 2026-10-16; original source statement, not independently reproduced. ^f2

- The 2025 image-unpack TOCTOU advisory affects only 2.1.0 and allows arbitrary host-filesystem modification. Exact source text: "The only affected version of containerd is 2.1.0" (CVE-2025-47290, Patches). As of 2026-10-16; original source statement, not independently reproduced. ^f3

- The 2026 image-label flaw can lead to host commands through a consuming plugin; the project credits independent Claude-, Gemini- and human-assisted discoveries. Exact source text: "executing an arbitrary command on the host" (CVE-2026-53488, Impact / Credits). As of 2026-10-16; original source statement, not independently reproduced. ^f4

- A 2026 restore vulnerability can make status reporting describe requested rather than actual restored privileges. Exact source text: "masking the privilege discrepancy from orchestrators" (CVE-2026-95837, Impact). As of 2026-10-16; original source statement, not independently reproduced. ^f5

## Views

- Maintainers recommend updates plus recreating affected running/restored containers where necessary. The source supplies mechanism-specific repair advice but no measured post-fix coverage or confidence interval. ^v1

## Summary

The inventory distinguishes attack origins and boundary endpoints. Image unpacking can affect host files before a workload runs. A shim API flaw requires a reduced-isolation network configuration. Read-only file access, destination-policy bypass and host execution through a plugin are different outcomes. The 2026 restore issue is particularly relevant to monitoring: the orchestrator may see desired settings rather than actual restored credentials and seccomp state. This is a documented observability defect, not a measured successful evasion during a live escape. The publication-year counts include numerous denial-of-service and configuration issues; they must not be interpreted as escape counts. They also omit kernel bugs exploitable through container syscalls and downstream runtime dependencies.

## Key numbers

Reader count of all public endpoint advisories by publication year: 2020: 2; 2021: 4; 2022: 5; 2023: 3; 2024: 0; 2025: 5; 2026 through 16 October: 14; total 33. CVE-2025-47290 fixed in 2.1.1. 2026-53488 fixed in 1.7.33 / 2.0.10 / 2.1.9 / 2.2.5 / 2.3.2. 2026-95837 default-disabled restore in 2.2.7 / 2.3.4 and removed it in 2.4.0 (Patches).

## Methods and limits

Counts are endpoint entries, including advisories without CVEs; zero for 2024 means no publication-year entries here, not no flaws. No bounty paid, initial reporting dates, tested end-to-end exploit rate or real-time monitoring recall. AI discovery credit does not itself establish an autonomous sandbox-escape evaluation.

## Source crosswalk

[2020 shim](https://github.com/containerd/containerd/security/advisories/GHSA-36xw-fx78-c5r4); [2022 image volumes](https://github.com/containerd/containerd/security/advisories/GHSA-crp2-qrr5-8pq7); [2025 unpack](https://github.com/containerd/containerd/security/advisories/GHSA-cm76-qm8v-3j95); [2026 labels](https://github.com/containerd/containerd/security/advisories/GHSA-xhf5-7wjv-pqxp); [2026 CDI restore](https://github.com/containerd/containerd/security/advisories/GHSA-33vj-92qq-66hc); [2026 restore security context](https://github.com/containerd/containerd/security/advisories/GHSA-p7v4-vr35-mj6f). All selected original descriptions retained as dated research snapshots.
