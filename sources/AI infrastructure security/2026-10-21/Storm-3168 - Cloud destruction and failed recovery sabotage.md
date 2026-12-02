---
type: source
kind: post
title: "Storm-3168: Agentic-driven cloud attacks using compromised service principals"
author: ["Microsoft Security Research","Weizman, Yossi","Mudi, Tushar"]
issued: 2026-09-25
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2026/09/25/storm-3168-agentic-driven-cloud-attacks-using-compromised-service-principals/"
accessed: 2026-10-21
tier: 3
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["AI-assisted cyber misuse incidents", "Application recovery, backup access and failure recurrence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Storm-3168: Agentic-driven cloud attacks using compromised service principals

## Provenance
Original vendor investigation imported from the October 21 Escher dot draft. Read the attack overview and technical analysis and checked all four factual blocks. Byline, author descriptions and HTML publication metadata were inspected; no DOI or arXiv identifier is stated. Accessed uses the run's local date, replacing the draft's next-day date.

## Who is behind it
Microsoft Security Research; Weizman is identified as Senior Security Researcher, Microsoft Defender for Cloud, and Mudi as Security Researcher II. The provider has telemetry access and promotes its defensive products; raw telemetry was not inspected.

## Facts
- Microsoft observed "two compromised service principals" in one tenant (Attack overview); most targeted storage accounts "were successfully deleted" (A seven-minute destructive sequence). Reported September 25, 2026 about early-June activity; original vendor observations. ^f1
- For SQL databases, "every deletion attempt failed"; against recovery protection locks there were "Multiple unsuccessful deletion attempts" (A seven-minute destructive sequence). As of September 25, 2026; original observations distinguishing attempted and successful destruction. ^f2
- Microsoft says "We could not confirm" whether a publicly exposed secret supplied initial access (Possible initial access). As of September 25, 2026; original investigation limit. No credential is reproduced here. ^f3
- Microsoft did not observe a ransom note or "confirm successful data exfiltration" (Destructive activity indicative of a ransomware-aligned objective). As of September 25, 2026; original investigation limit. ^f4

## Views
- Microsoft infers automation from timing, overlapping tokens and divided work (Coordinated automation). Its link to agentic ransomware draws on [Sysdig's JADEPUFFER report](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion), not separately read here. This does not independently validate AI attribution. ^v1

## Reading limits
Original prose and author metadata checked; images, linked artifacts and raw telemetry unverified. The article supplies no verified containment, revocation or restoration endpoint for the victim.
