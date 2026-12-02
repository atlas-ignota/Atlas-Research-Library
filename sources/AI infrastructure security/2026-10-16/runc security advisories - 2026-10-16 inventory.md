---
type: source
kind: dataset
title: "runc Security Advisories"
author: ["runc maintainers"]
publisher: "Open Container Initiative / GitHub"
link: "https://github.com/opencontainers/runc/security/advisories"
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

# runc Security Advisories

## Provenance

Snapshot of all 13 public repository advisories returned by GitHub’s unauthenticated repository security-advisories API (per_page=100), checked against the public index. Read summaries for the entire list and Impact/Patches portions of 2021-30465, 2024-21626 and the November 2025 trio. The dated JSON and selected original descriptions are in the lane run folder.

## Who is behind it

The maintainers publish the advisories. This is authoritative project disclosure metadata but is not a census of all runc vulnerabilities or all kernel vulnerabilities reachable from runc containers.

## Facts

- The snapshot contains 13 advisories; three were published on 5 November 2025 and explicitly concern container escape. Exact source text: "container escape via" (GHSA-9493-h29p-rfm2 summary). As of 2026-10-16; original source statement, not independently reproduced. ^f1

- The 2024 file-descriptor issue includes multiple breakout variants within one CVE. Exact source text: "all four attacks can lead to full control of the host system" (CVE-2024-21626, Impact). As of 2026-10-16; original source statement, not independently reproduced. ^f2

- The 2021 mount race requires custom volume configuration; the maintainers report a Kubernetes reproducer. Exact source text: "reproducer using Kubernetes" (CVE-2021-30465, Summary). As of 2026-10-16; original source statement, not independently reproduced. ^f3

## Views

- The runc maintainers recommend user namespaces and LSM hardening but say they do not entirely block the 2021 mount-race issue. This is configuration-specific mechanism evidence, not a measured annual escape probability. ^v1

## Summary

The public index supplies a reproducible publication-year series. It also shows why counting every advisory as an escape is wrong: directory creation, inherited capabilities, rootless cgroups and LSM bypasses have different impacts and starting privileges. The November 2025 set contains three related flaws fixed together, not three independent years of evidence. The 2024 advisory describes several exploit variants under a single identifier. Crucially, the repository index omits the older CVE-2019-5736, so its zero entries in earlier years cannot establish zero historical flaws. Counts below are all public advisories in this endpoint, not a claim about complete CVE coverage, working exploit counts, or wildcard kernel attack surface.

## Key numbers

Reader count by advisory publication year: 2020: 2; 2021: 2; 2022: 1; 2023: 2; 2024: 2; 2025: 3; 2026 through 16 October: 1. These sum to 13. The 2025 escape trio is CVE-2025-31133 / 52565 / 52881, fixed in 1.2.8, 1.3.3 and 1.4.0-rc.3. CVE-2024-21626 fixed in 1.1.12; CVE-2021-30465 in 1.0.0-rc95.

## Methods and limits

API pagination was checked by requesting 100 entries and receiving 13. CVE-number year can differ from publication year (2019-19921 was published in 2020). No award amounts, wild-use counts or detection-at-escape clocks. See the separate Snyk disclosure note for 2024 report/fix timing. Broad titles and severity are not proof of end-to-end host execution.

## Source crosswalk

- [2021 mount-race advisory](https://github.com/opencontainers/runc/security/advisories/GHSA-c3xm-pvg7-gh7r).
- [2024 file-descriptor advisory](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv).
- [2025 masked paths](https://github.com/opencontainers/runc/security/advisories/GHSA-9493-h29p-rfm2), [procfs write redirects](https://github.com/opencontainers/runc/security/advisories/GHSA-cgrx-mc8f-2prm), [console races](https://github.com/opencontainers/runc/security/advisories/GHSA-qw9x-cqr3-wc7r).

These are linked original advisories, not independent confirmation of the index.
