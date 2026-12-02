---
type: source
kind: post
title: "Have you patched? Are you sure? The story of the sticky Supermicro BMC bugs"
author: ["Ivanov, Anton"]
issued: 2026-01-26
publisher: "Binarly"
link: "https://www.binarly.io/blog/have-you-patched--are-you-sure--the-story-of-the-sticky-supermicro-bmc-bugs"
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

# Have you patched? Are you sure? The story of the sticky Supermicro BMC bugs

**Provenance.** Original third installment and patch retest, followed from the 2025 analyses. Read the complete text recovered from the publisher's embedded Next.js document; date and author come from page metadata. This extends the assigned January 2025 branch through January 2026.

**Who is behind it.** Binarly's Anton Ivanov analyzes successive vendor fixes and supplies laboratory evidence, while advertising commercial detection. Supermicro confirmed the newly assigned CVEs according to the author. No independent fleet audit or research funding is supplied.

## Facts

- The author dates the final patch round "In January, 2026" (The final fixes). As of January 26, 2026; original researcher report of vendor releases for CVE-2025-12006 and -12007, not an exact SKU-by-SKU shipment date. ^f1

- The tested fixed X12STW-F version is "01.08.08" and X13SEM-F version "01.06.10" (The final fixes, respective board discussions). As of January 26, 2026; original code review and downgrade tests, also listed in the separately read vendor January advisory. ^f2

- For X13SEM-F, the fixes were "implemented in the libipmi.so library" instead of the OP-TEE kernel (The final fixes, final qualifications). As of January 26, 2026; original code-analysis observation about where the new checks execute. ^f3

## Views

- Binarly concludes the described image-region manipulation bugs are fixed in the examined latest builds, while qualifying that signing keys were not rotated. It assesses that a root attacker could bypass the checks implemented in the BMC OS library; no new root-privilege bypass is demonstrated here. Its broad claim that potential region-manipulation attacks are blocked is an assessment from code review, not a formal proof. ^v1

## Summary

The third installment describes bypasses of the September fixes, assigned CVE-2025-12006 and -12007. It then reviews January changes tying the parsed metadata to the bytes covered by the image digest, restricting region layout and blocking tested downgrades. Its conclusion supports closure of the reported manipulation methods on two specific boards, with explicit limits concerning root privileges and signing-key reuse. This is stronger evidence than a vendor patch announcement, but narrower than fleet assurance.

## Key numbers

- Three patch rounds: January 2025, September 2025, January 2026 (opening chronology). Final tested builds: X12STW-F 01.08.08 and X13SEM-F 01.06.10 (The final fixes).

## Methods and limits

No exploitation-in-the-wild claim, customer patch uptake, repair duration or exact binary-publication day. The author's root-level caveat prevents interpreting the final fix as recovery from an already hostile BMC OS.
