---
type: source
kind: post
title: "Ghost in the Controller: Abusing Supermicro BMC Firmware Verification"
author: ["Ivanov, Anton"]
issued: 2025-07-02
publisher: "Binarly"
link: "https://www.binarly.io/blog/ghost-in-the-controller-abusing-supermicro-bmc-firmware"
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

# Ghost in the Controller: Abusing Supermicro BMC Firmware Verification

**Provenance.** Original technical analysis of the January 2025 NVIDIA-reported bugs, found through the assigned Supermicro branch. fetch-source returned only a title and Skip to main content. Read the actual article recovered from the downloaded page's embedded Next.js document, preserving paragraph text; author and date verified in its page metadata.

**Who is behind it.** Anton Ivanov writes for firmware-security vendor Binarly. The article separates NVIDIA's initial discoveries from Binarly's analysis and new findings. Scanner-accuracy and product claims are marketing, not independently measured here; no external research funding is stated.

## Facts

- The described firmware-update attack assumes "administrative privileges on the BMC" (introductory attack description). As of July 2, 2025; original analysis. This is a post-administration persistence route, not an unauthenticated network-entry finding. ^f1

- Binarly confirmed its modified image using "By emulating the firmware image in QEMU" (CVE-2024-10237). As of July 2, 2025; original emulation demonstration on MBD-X12DPG-OA6 firmware 01.04.16, not a reported customer infection. ^f2

- The vendor fix added "fwmap_offset_check" and "fwmap_attr_check" (CVE-2024-10237, fix discussion). As of July 2, 2025; original code analysis identifying offset and signed-attribute checks, with later bypass details deferred. ^f3

- An internal firmware corpus scan identified "hundreds of different Supermicro products" (A look on the BMC ecosystem). As of July 2, 2025; original vendor dataset result. No internet host count, scan date or deployed-device denominator is given. ^f4

## Views

- After experiments, Binarly judged the added checks insufficient. It recommends authentic vendor downloads and integrity checks and promotes automated firmware inspection. Its argument is that correct signature cryptography can coexist with flawed selection of the bytes authenticated; confidence is not quantified. ^v1

## Summary

The article dissects CVE-2024-10238 and -10239 as uploaded-image parser overflows and -10237 as a logic flaw in authenticated image-region selection. Reordering or redefining regions lets the validator approve an image whose executed content differs from the genuine signed content. It also distinguishes an X12STL-F physical-flash experiment from a separate remotely deliverable validation flaw subsequently called CVE-2025-6198. The original January disclosure belongs to NVIDIA and Supermicro; this July post contributes Binarly's analysis and the lead to further bypasses.

## Key numbers

- Three initial CVEs; MBD-X12DPG-OA6 01.04.16 is the stated emulation target (CVE-2024-10237). Hundreds refers to product images, not compromised servers (ecosystem section).

## Methods and limits

Research and internal-corpus findings. Does not report in-the-wild exploitation. Subsequent work: [[Broken Trust - Binarly Supermicro patch bypasses 2025]] and [[Sticky Supermicro BMC bugs - final patches and remaining limits]].
