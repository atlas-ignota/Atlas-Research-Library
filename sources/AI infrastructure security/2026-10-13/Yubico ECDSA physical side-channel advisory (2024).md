---
type: source
kind: webpage
title: "Security Advisory YSA-2024-03"
author: ["Yubico"]
issued: 2024-09-03
publisher: "Yubico"
link: "https://www.yubico.com/support/security-advisories/ysa-2024-03/"
report-number: "YSA-2024-03"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Hardware attacks on model custody and confidential computing"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Security Advisory YSA-2024-03

**Provenance.** Vendor confirmation of NinjaLab's EUCLEAK work; attack conditions and ECDSA/FIDO mitigations read. Research report remains a separate lead.

**Who is behind it.** Authenticator vendor with product/reputational interests; acknowledges Infineon-library weakness.

## Facts

- Attack needs "physical possession" and "specialized equipment" (Summary/Attack conditions) to recover affected ECDSA private keys. As of September 3, 2024; vendor confirmation of [NinjaLab EUCLEAK](https://ninjalab.io/eucleak/), read by delegated researcher. ^f1
- Depending on policy, attack may also require "username, PIN, account password, or authentication key" (attack conditions). Same date; vendor condition, not a completed organization-login incident. ^f2

## Views

- Yubico continues recommending FIDO and prompt deregistration of lost devices; no comparison trial supplied. ^v1
