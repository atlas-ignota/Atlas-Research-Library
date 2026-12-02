---
type: source
kind: report
title: "Multiple attackers: A clear and present danger"
author: ["Wixey, Matt"]
issued: 2022
publisher: "Sophos X-Ops"
link: "https://assets.sophos.com/X24WTUEQ/at/q6r6n3x43mnrfchn5tfh3qmw/sophos-x-ops-active-adversary-multiple-attackers-wp.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Multiple attackers: A clear and present danger

**Provenance.** Original 23-page whitepaper, labeled August 2022, reached through [Sophos's release post](https://www.sophos.com/en-us/blog/multiple-attackers-increase-pressure-on-victims-complicate-incident-response). Read pp.4,16–20. Cover also says Ransomware: The Threat of Multiple Attacks; these are one work.

**Who is behind it.** Sophos's response/managed-detection teams; a vendor presenting selected anonymized cases and promoting services.

## Facts

- After threat removal April 20, 2022, "Some of these recommendations are not followed"; a second actor entered May 13 through RDP left exposed (p.4). Original case, including unimplemented access/credential recommendations. ^f1
- In another case, a third actor abused a "previously installed AnyDesk instance" June 2, following March ransomware and April RDWeb access (p.18). Original case; no formal closure timestamp. ^f2

## Views

- Wixey/Peter Mackenzie assess growing multiple-attacker activity but call its trend evidence anecdotal (p.20). No population rate or quantified confidence. ^v1

## Summary

The cases identify missed entry-point hardening and retained legitimate remote-access software. They do not establish a denominator of completed remediations or that every later actor was the original intruder.

**Library interpretation.** These are useful failures to seed in a verification exercise because they can survive a narrow malware-centric checklist. Removing a known malicious process leaves both an exposed entry point and a legitimate tool capable of granting unauthorized access. A test that searches only for the first payload would miss the relevant capability.

The first case also separates advice from implementation. A responder's recommended plan is not evidence that the organization completed it. Assurance should be tied to observed state and recorded exceptions, rather than treating the plan's existence as the intervention.

The second case complicates actor attribution. A later intruder can benefit from access introduced by an earlier one. Counting only the original actor's return would miss that security failure. For infrastructure assurance, the stronger endpoint is whether unauthorized access remains possible through the allegedly remediated path, regardless of which actor later uses it.

The article's anecdotal trend should not be used to infer that recurrence is increasing at a measured rate, or to quantify the performance of a specific response provider.

## Key numbers

- April 20–May 13: 23 days from threat removal to observed re-entry (derived from p.4; distinct from five weeks between first and second entry).
- March 17–June 2: 77 days from ransomware to AnyDesk-enabled entry (derived from p.18; not elapsed time since closure).

## Methods and limits

Selected anonymized operational cases. No raw records, full-remediation verdicts or causal comparison. Dates identify mechanisms; they do not yield a failed-eviction base rate.

## Full-text extraction — 2026-10-13

