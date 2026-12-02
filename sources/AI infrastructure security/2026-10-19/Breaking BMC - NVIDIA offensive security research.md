---
type: source
kind: report
title: "Breaking BMC: The Forgotten Key to the Kingdom"
author: ["Zabrocki, Adam","Tereshkin, Alex"]
publisher: "NVIDIA"
link: "https://resources.nvidia.com/en-us-security-research"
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

# Breaking BMC: The Forgotten Key to the Kingdom

**Provenance.** Original 11-page NVIDIA paper reached through its June 5, 2025 technical blog. Read the technical chain, demonstration captions, vendor disclosure and recommendations. Direct PDF: https://cdn.pathfactory.com/assets/10412/contents/973990/330c6e7d-0f80-4cf4-836e-8d45045c051c.pdf . No publication date is printed in the paper, so issued is omitted. The companion blog's AI-generated summary was excluded.

**Who is behind it.** Authors are NVIDIA's Director of Offensive Security and Principal Systems Software Engineer in Offensive Security. Although the paper describes OSR as autonomous, it remains an internal team evaluating a supplier used in NVIDIA products. No external funding is stated.

## Facts

- Researchers gained host access with "the host machine’s disk was unencrypted" (Privilege Escalation via Authenticated BMC Access). As of the undated paper retrieved October 19, 2026; original lab chain. They changed boot settings through KVM; this does not demonstrate encrypted model-weight extraction. ^f1

- They could "alter host-side NVRAM variables" including Secure Boot settings (host SPI-flash discussion preceding Figure 18). As of this report; original proof of concept after BMC access, with flash contents verified before modification. ^f2

- A later telemetry overflow demonstrated "shellcode execution without valid credentials" (Figure 20 caption). As of this report; original laboratory proof of concept, not an observed external attack. ^f3

- The paper notes "a single vulnerability was assigned two CVEs" in many cases (Vulnerabilities Identified). As of this report; original disclosure account explaining overlapping NVIDIA and supplier identifiers. ^f4

## Views

- The authors recommend isolation, exploit mitigations, secure development and reduced API exposure. They argue configuration alone does not repair underlying architecture; no quantitative assurance level or mitigation benchmark is supplied. ^v1

## Summary

The paper follows a chain from IPMI timing and hash exposure to valid credentials, KVM host access, insecure internal APIs, credential recovery, memory access and firmware-state changes. It also presents a separate pre-authentication overflow. Host encryption and BIOS configuration are material prerequisites in the demonstrated pivot. Its supplier/NVIDIA dual-CVE explanation prevents counting the same defect twice. The paper provides mechanisms and laboratory demonstrations, rather than a case history of an attacked AI cluster.

## Key numbers

- The Vulnerabilities Identified section lists eighteen NVIDIA CVE identifiers; this is not eighteen separate incidents or necessarily eighteen distinct supplier-plus-OEM defects.

## Methods and limits

No exact tested SKU/build is pinned to every exploit in the narrative, no public patch-by-CVE timeline, no attack victim and no weights-theft result. Consult the separate NVIDIA bulletins for their specific affected products. Sections and figure captions are used because the paper has no printed page numbers.
