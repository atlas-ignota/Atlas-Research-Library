---
type: "source"
kind: "report"
title: "Location Verification for AI Chips (May 2025 issue brief)"
author: ["Brass, Asher"]
issued: "2025-05-16"
publisher: "Institute for AI Policy and Strategy"
link: "https://www.iaps.ai/research/location-verification-for-ai-chips"
accessed: "2026-10-14"
tier: 3
areas: ["AI infrastructure security"]
topics: ["AI chip diversion and export verification"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Location Verification for AI Chips (May 2025 issue brief)

**Provenance.** Read the complete IAPS issue-brief webpage, explicitly dated May 2025 in its body. This brief is distinct from the linked 2024 full technical report by Brass and Onni Aarne. The video at ping-location.info could not be retrieved by the parallel reader; its implementation and sample distribution remain unverified.

**Who is behind it.** Brass writes for IAPS, advocating stronger chip export-control enforcement. The brief's prototype description and costs support that proposal; no independent testing report accompanies it.

## Facts

- IAPS reports that an H100 location-verification mechanism has been "successfully prototyped" and describes a Singapore landmark bounding a chip to "within 300 miles of Singapore" (paragraph before screenshot). As of May 2025; first-party report of a demonstration, without underlying trials read here. ^f1
- The engineering budget is under $1m for firmware/software and $2.5–12.5m/year for 100–500 landmarks at $25,000 each (implementation steps/endnotes). The brief says "We estimate" (step 1). As of May 2025; original estimates, not procurement results. ^f2

## Views

- Brass favors owner-initiated signed-ping verification. It cannot operate while chips are unpowered in transit/storage. No geographic error distribution, relay attack result or adversarial key-extraction test is presented. ^v1

## Objections and adoption — 2026-10-17, codex-1, gpt-6 (Codex)

**Provenance.** Read the complete current original webpage, including all seven FAQs, in helper text de9e063923835f5f.txt. The page retains the May 2025 issue-brief date; no revision history was located, so these FAQ formulations are verified as of October 17, 2026, not established as present before NVIDIA's August 2025 post. No new work or version-specific source note created; existing topics retained.

**Views.**
- Brass says verification is "initiated and controlled by the chip’s owner" (FAQ Q3), signing a ping with the hardware root of trust. He says this need not disclose user/workload data. This is a property claimed for his proposed protocol, not an independent cybersecurity or privacy-law opinion. ^c1-20261017-objections-v1
- He distinguishes approximate location verification from geofencing that would "forcibly disable a chip outside a zone" (FAQ Q4), which he considers harder and potentially abusive. This directly qualifies objections that treat any location check as a shutdown mechanism. ^c1-20261017-objections-v2
- He proposes low-risk/small-vendor exceptions and suggests verification could support "more permissive export control rules" (FAQ Q5). FAQ Q6 allows chipmaker or neutral-US-entity landmarks under BIS standards, audits and physical checks. These are suggested adoption incentives and governance arrangements, not evidence of global uptake. ^c1-20261017-objections-v3

**Limits and cross-check.** The FAQ does not empirically settle the security, data-sovereignty or customer-trust objections. Compare [[No Backdoors. No Kill Switches. No Spyware]], [[CTA comments to OSTP - Chip Security Act objections 2025]], and the September 2026 joint trade-association letter. NVIDIA's later optional monitoring statement is compatible with some software-based verification, but neither source establishes compulsory participation or operator acceptance.
