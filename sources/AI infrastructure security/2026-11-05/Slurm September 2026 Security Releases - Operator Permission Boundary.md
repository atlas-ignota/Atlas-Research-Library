---
type: "source"
kind: "post"
title: "Slurm versions 26.05.4, 25.11.8, and 25.05.9 are now available"
author:
  - "Wickberg, Tim"
issued: "2026-09-02"
publisher: "SchedMD slurm-announce"
link: "https://lists.schedmd.com/mailman3/hyperkitty/list/slurm-announce@lists.schedmd.com/thread/3YAYJNR6YFN6NLR3S5GVOI6BOTMEZUG5/"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Hardware control authority and firmware recovery"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://lists.schedmd.com/mailman3/hyperkitty/list/slurm-announce@lists.schedmd.com/thread/3YAYJNR6YFN6NLR3S5GVOI6BOTMEZUG5/"
---

# Slurm versions 26.05.4, 25.11.8, and 25.05.9 are now available

## Provenance
Original public slurm-announce message, retrieved with the prescribed helper. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
SchedMD's Tim Wickberg announces vendor releases. This is authoritative for the stated changes, with no independent assessment of installed clusters.

## Facts
- CVE-2026-65140 describes privilege escalation from existing operator authority through the accounting database. Exact excerpt: "Fix a privilege escalation where an operator could alter Administrator accounts through the accounting database." (Changelog excerpt / CVE-2026-65140). As of 2026-09-02. Original institutional account. ^f1
- Public availability of releases 26.05.4, 25.11.8 and 25.05.9 is announced on 2 September 2026. Exact excerpt: "Slurm versions 26.05.4, 25.11.8, and 25.05.9 are now available and include a number of security fixes" (Opening paragraph). As of 2026-09-02. Original institutional account. ^f2
- Support-customer notification and requested patch provision preceded the public release announcement. Exact excerpt: "Slurm support customers were informed on August 19th and provided patches on request." (Second paragraph). As of 2026-08-19. Original institutional account. ^f3
- Other announced fixes address skipped credential checking, container cleanup, accounting queries and malformed requests. Exact excerpt: "Fix sbcast shared objects skipping credential verification." (Changelog excerpt / CVE-2026-65107). As of 2026-09-02. Original institutional account. ^f4

## Views
- The announcement presents these releases as security fixes; it provides no broader assurance about cluster resistance. ^v1

## Summary
The release message documents a concrete scheduler/accounting privilege boundary and several other hardening changes. Its stated operator-to-Administrator escalation must not be widened into an unauthenticated compromise claim. The earlier support notification, patch availability and later public announcement have different dates. The linked changelog excerpt does not establish how many clusters installed fixes, which deployment configurations remain exposed or whether any observed exploitation occurred.

## Key numbers
- Security releases 26.05.4, 25.11.8, 25.05.9 announced 2 September 2026; support notification 19 August (opening paragraphs).

## Methods and limits
Vendor announcement and excerpted changes only. Exact affected-version ranges, independent regression results, deployed remediation and GPU/model-weight consequences are not established.
