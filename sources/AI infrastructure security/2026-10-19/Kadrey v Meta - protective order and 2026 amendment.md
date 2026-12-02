---
type: "source"
kind: "judgment"
title: "Kadrey v. Meta Platforms, Inc. — Stipulated Protective Order for Litigation Involving Patents, Highly Sensitive Confidential Information and/or Trade Secrets; amended July 28, 2026"
author: ["Hixson, Thomas S.","United States District Court, Northern District of California"]
issued: "2024-01-25"
publisher: "United States District Court, Northern District of California"
link: "https://storage.courtlistener.com/recap/gov.uscourts.cand.415175/gov.uscourts.cand.415175.90.0.pdf"
report-number: "3:23-cv-03417-VC, ECF 90; amended ECF 777 (2026-07-28)"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Kadrey v. Meta Platforms, Inc. — Stipulated Protective Order for Litigation Involving Patents, Highly Sensitive Confidential Information and/or Trade Secrets; amended July 28, 2026

**Provenance.** Entered protective order, read in the ECF 90 RECAP PDF and its ECF 777 amended edition on GovInfo. Found through the January 22 discovery ruling. The later order adds privilege/clawback provisions; it reproduces the inspection rules. Other edition: [ECF 777, July 28, 2026](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-03417/pdf/USCOURTS-cand-3_23-cv-03417-47.pdf). Kadrey v Meta - protective order and 2026 amendment - Full text

**Who is behind it.** Magistrate Judge Thomas S. Hixson entered terms negotiated by the authors and Meta. This is a binding discovery arrangement, not an independent assessment that these controls prevent exfiltration. The public order describes how future protected discovery is handled; it is not itself confidential discovery.

## Facts

- The source-code provisions are conditional, rather than a command to disclose all code or weights: "To the extent production of source code becomes necessary in this case" (ECF 777, §9(a), printed p.16). As of 2026-07-28. Original order. ^f1
- Code inspection uses a secured computer and room at producing counsel’s office; Meta’s location is Palo Alto. It requires at least two business days’ notice and forbids use of Internet/network devices by reviewers: "The source code shall be made available for inspection on a secured computer" (ECF 777, §9(c), printed p.17). As of 2026-07-28. Original order. ^f2
- Limited paper excerpts for litigation are allowed, with production within three business days; paper must be locked up, cannot be photographed or digitized, and deposition copies are retrieved: "shall not create any electronic or other images of the paper copies" (ECF 777, §9(d)–(e), printed pp.17–18). As of 2026-07-28. Original order. ^f3
- Expert access requires advance disclosure of identity, résumé, employer, five years of paid engagements/funding and testimony; the designator has 14 days to object: "within 14 days of delivering the request" (ECF 777, §7.4(a)(2)–(c), printed pp.14–15). As of 2026-07-28. Original order. ^f4
- Notes may leave the room, but may not contain copied source code; powered-off phones are a specific exception to the recording-device exclusion: "may not copy the Source Code into the notes" (ECF 90, §9(g)–(h), printed pp.17–18). As of 2024-01-25. Original order. ^f5
- The July 2026 amendment extends Rule 502(d) protection to privileged/work-product production, rather than establishing a new grant of technical access: "whether inadvertent or otherwise, is not a waiver" (ECF 777, printed p.2). As of 2026-07-28. Original amending order. ^f6

## Views

- Hixson’s order makes the party opposing expert disclosure bear the burden of showing that risk under proposed safeguards outweighs the recipient’s need (§7.4(c)). This is the rule for resolving objections, not a finding that every expert is safe. ^v1

## Summary

The order provides a lawful inspection route for proprietary source code if that code becomes discoverable. Source code receives the protections of the attorneys’ eyes only category, including expert screening and a patent-prosecution bar. The protocol specifies a secured room and computer, scheduled access, identity/entry records, possible visual monitoring for unauthorized copying, and restrictions on recording devices. It prohibits reviewers from copying code onto electronic media. It does not expressly establish that Meta’s model parameter weights were ordered produced or inspected.

The copying restriction has important exceptions. Reviewers may obtain limited paper excerpts reasonably necessary for litigation, make further paper copies for specified case needs, and take non-code notes out of the room and digitize those notes. Paper source-code copies must be secured; they cannot be turned into electronic images. The order also preserves a procedure for contesting whether requested paper excerpts are excessive. These qualifications matter when describing the regime as “no copies.”

The January 2024 order and July 2026 amended edition are kept together as versions of the same protective arrangement. The amendment addresses attorney-client/work-product clawback. Neither edition is a production inventory or evidence that an inspection environment was configured exactly as specified. For what the court actually ordered produced from post-training datasets, see [[Kadrey v Meta - January 2025 post-training data production]].

## Key numbers

- At least two business days’ inspection notice; three business days for requested paper excerpts (§9(c)–(d)).
- Fourteen days to object to an identified expert; preceding five years of engagements and testimony disclosed (§7.4).

## Methods and limits

Read the source-code, expert, use, export and amendment provisions in both editions. Physical PDF and printed page numbers differ: ECF 777’s printed p.17 is PDF p.23. No underlying proprietary material or access log was inspected. Do not describe the reviewer-device prohibition as proof of a physically air-gapped installation.
