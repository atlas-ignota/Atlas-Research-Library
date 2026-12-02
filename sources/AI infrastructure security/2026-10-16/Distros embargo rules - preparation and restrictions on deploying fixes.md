---
type: "source"
kind: "webpage"
title: "Distros mailing lists: how to use the lists and handling of embargoed information"
author: ["OSS-Security","Openwall"]
publisher: "OSS-Security"
link: "https://oss-security.openwall.org/wiki/mailing-lists/distros"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Defensive preparation during coordinated disclosure and restricted AI access"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
license: "CC Attribution-Noncommercial-Share Alike 3.0 Unported"
edition: "Live policy; page last modified 2025-07-02; read 2026-10-16"
status: "unreviewed"
standing: "noncanonical"
---

# Distros mailing lists: how to use the lists and handling of embargoed information

**Provenance.** Read the actual (linux-)distros rules, especially How to use and Handling of embargoed information. Found through embargo-process searches. Last-modified metadata is retained as edition information, not assumed to be initial publication.

**Who is behind it.** Maintained by Openwall and participating distribution security teams; operational list policy, not an evaluation of effectiveness. Public provider of the coordination infrastructure.

## Facts
- The "maximum acceptable embargo period" is 14 days; periods below seven days are preferred (How to use). As accessed October 16, 2026; original current rule. Upstream/kernel coordination may precede this particular list clock. ^f1
- Reports must give vendors "actionable information" (same section). Original rule. Preparing distro fixes is the purpose, not evidence installations were protected. ^f2
- Member teams must not spread even derived information to customers, including "delivering or deploying undocumented fixes" (Handling). Original rule. There is a narrow exception for maximally non-revealing changes to infrastructure essential to the distro users' security. ^f3
- Membership requires a track record of releasing fixes "within 10 days" after publicity, preferably much sooner (Membership criteria). Original requirement; this is release performance, not end-user uptake. ^f4

## Views
- List maintainers prefer short actionable coordination and explicit public reporting. Their rules restrict private competitive advantage and make most protection through downstream installation a post-embargo event. This latter timing implication follows from the rule, not a measured adoption study. ^v1

## Summary
A distribution's private preparation window cannot automatically be treated as a window during which its customers are being patched. The rules permit internal investigation and coordinated package preparation while generally prohibiting distribution or deployment of secret fixes to customers. A narrow infrastructure exception is not a fleet-wide permission. The maximum starts when the issue reaches these lists; it does not cap the entire prior vendor disclosure process.

## Key numbers
- Maximum 14 days; preferred under seven; membership release track record within ten days after publicity (f1,f4).

## Methods and limits
Rules describe permitted behavior, not compliance or coverage. No deployed-system counts. Compare the separately published [[Distros list statistics for 2023 - disclosure clocks and their limits]], whose measured endpoint is posting, not protection.
