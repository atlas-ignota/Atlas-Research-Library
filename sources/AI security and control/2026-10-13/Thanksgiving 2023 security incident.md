---
type: "source"
kind: "post"
title: "Thanksgiving 2023 security incident"
author: ["Prince, Matthew","Graham-Cumming, John","Bourzikas, Grant"]
issued: "2024-02-01"
publisher: "Cloudflare Blog"
link: "https://blog.cloudflare.com/thanksgiving-2023-security-incident/"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication","Compromised incident-response channels and identity trust"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Thanksgiving 2023 security incident

**Provenance.** Named-company postmortem found through the Okta incident chain; main and delegated readers checked attack timeline and Code Red remediation.

**Who is behind it.** Cloudflare's CEO, CTO and security leadership report their own incident. A security vendor defending its architecture; a corroborating CrowdStrike assessment is described but not supplied.

## Facts

- Missed rotation of one token and three service accounts enabled November access; attacker viewed tickets about "even our response to the Okta incident itself" (November 15 timeline; November 2023). Original victim account of response artifacts, not live calls. ^f1
- Cloudflare rotated "more than 5,000 individual credentials", triaged "4,893 systems" and "deleted all HAR files" from its wiki (Code Red Remediation and Hardening Effort; completed/ongoing work reported February 2024). Original reported changes. ^f2

- The skipped token and three accounts remained usable because "mistakenly it was believed they were unused" (October 18 subsection). They enabled Atlassian entry November 15 after October's Okta response. As of November 2023; original victim reconstruction, reread October 13, 2026. This establishes incomplete credential remediation, without proving the same actor was fully evicted and later returned. ^f3
- On November 16, the actor created an additional Atlassian identity "so that they’d have persistent access"; it installed Sliver through ScriptRunner on November 22. Original victim timeline: deactivation of the exposed service account alone would leave these additional paths. ^f4
- Cloudflare says CrowdStrike independently confirmed the "last evidence of threat activity" at November 24, 10:44 (opening and assessment discussion). Original victim description of a hired independent assessment; the assessment itself is not public here. As of February 1, 2024; a last-observed event is not proof that every possible access surface was tested. ^f5

## Views

- Cloudflare chose comprehensive hardening to prevent exposed operational knowledge enabling reentry; nation-state attribution is its assessment (Code Red; opening discussion). Confidence not quantified. ^v1

## Summary

The intruder used credentials missed after the earlier Okta breach to reach Atlassian material, including response tickets. Cloudflare reports broad credential rotation, segmentation, machine rebuilding and removal of sensitive diagnostic archives. This connects a named response-information exposure with implemented remediation.

**Library inference.** A response record can remain useful to an attacker after the incident it describes has ended. It may reveal which systems were examined, how access is granted and what responders believe has been revoked. The relevant communication surface therefore includes tickets and wikis, not just a live war room. Protecting a bridge while leaving its working records in an exposed collaboration system would address only one path.

The missed credentials also suggest a useful acceptance criterion for recovery: an inventory-backed check of all potentially exposed credentials, including nonhuman accounts. A statement that rotation was performed is weaker than an accounting of what was included and what remained valid. The case does not establish which inventory method would have prevented the miss.

The remediation numbers measure work performed, not effectiveness against future intrusion. Rebuilding systems and removing archives are concrete changes, but the public account cannot establish a counterfactual. Attribution and claims about unaffected customers remain the company's account. No published evidence here shows that attackers overheard live response discussion or successfully issued instructions as responders.

## Key numbers

- One token plus three service accounts missed rotation (^f1).
- More than 5,000 credentials rotated; 4,893 systems triaged (^f2).

## Methods and limits

First-party logs and described external corroboration. Public report omits the independent assessment and cannot establish a general rate of missed credentials.

## Reading for post-remediation recurrence — 2026-10-13

Reread the original post's October credential decisions, November entry, persistence creation and final CrowdStrike assessment passages. The exact miss was an incorrect unused-credential judgment, not failure to rotate every known active credential. Added ^f3–^f5 to distinguish that miss, newly created access, and the reported independent observation.

**Library inference.** A credential inventory needs evidence about actual acceptance, including credentials thought unused. Verification should also enumerate identities and installed management tools created after the initial entry. This case has more than the operator's unsupported final word because an outside assessment is described, but it still lacks the published underlying report or an exhaustive challenge of every surface. No recurrence denominator is provided.

## Full-text upkeep — 2026-10-14

Original source retrieved or read through primary web access, but no applicable reproduction grant was verified. Kept wanted; no confidential-document or exhausted-download claim.

Checked route: [https://blog.cloudflare.com/thanksgiving-2023-security-incident/](https://blog.cloudflare.com/thanksgiving-2023-security-incident/). The library does not contain a new complete reproduction from this pass.
