---
type: source
kind: webpage
title: "Security Bulletin: NVIDIA DGX A100 - January 2024"
author: ["NVIDIA"]
issued: 2024-01-11
publisher: "NVIDIA"
link: "https://nvidia.custhelp.com/app/answers/detail/a_id/5510"
report-number: "5510"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Bulletin: NVIDIA DGX A100 - January 2024

**Provenance.** Original vendor bulletin and its separately identified firmware-container release documentation: https://docs.nvidia.com/dgx/dgxa100-fw-container-release-notes/ver-23-12-1.html . Read descriptions, vectors, update row and revision history. The release page establishes package contents; its filename timestamp is not treated as public availability.

**Who is behind it.** NVIDIA supplies A100 systems and issues this first-party patch guidance. The document distinguishes BMC and SBIOS issues; both appear in the same advisory but have different fix versions.

## Facts

- CVE-2023-31024 permits "stack memory corruption" in the host KVM daemon, with vector "AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H" (Details, matching row). As of January 11, 2024; original vendor disclosure of a network, unauthenticated, high-complexity path. ^f1

- BMC fix "00.22.05" is obtained via container "23.12.1" (Security Updates, DGX A100 BMC row and note). As of January 11, 2024; original vendor claim. SBIOS 1.25 is a separate component fix. ^f2

- History dates initial release "January 11, 2024" and explains removing H100 from the update: "Issue was fixed in August 2023." (Revision History, January 17 entry). As of January 25, 2024 revision; original correction, preventing a false January H100 patch date. ^f3

## Views

- NVIDIA recommends the firmware-container update through its Enterprise Support Portal and configuration-specific assessment. ^v1

## Summary

The BMC rows cover KVM memory corruption, token leakage, input validation, authentication and LDAP handling, alongside separate SBIOS issues. A100 BMC versions earlier than 00.22.05 are listed as affected. The linked 23.12.1 documentation corroborates the package/BMC pairing and identifies additional upstream AMI CVEs addressed there; it does not supply a reliable first-publication date for that binary. The January bulletin date therefore dates the public advisory, not necessarily the earliest fix availability.

## Key numbers

- BMC 00.22.05 in container 23.12.1; SBIOS 1.25 (Security Updates). CVE-2023-31024 is vendor-scored 9.0 (Details).

## Methods and limits

Some other KVM rows have AV:L despite network-packet descriptions; retain each specific vector rather than generalizing all listed bugs as remote. No exploitation or operator rollout is reported.
