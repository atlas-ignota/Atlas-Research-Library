---
type: source
kind: post
title: "TRISIS Takeaways: Defensive Techniques and Trench-Building for the Blue Team"
author: ["Wylie, Jimmy","Wightman, Reid"]
issued: 2018-06-26
publisher: "Dragos"
link: "https://www.dragos.com/blog/industry-news/trisis-takeaways-defensive-techniques-and-trench-building-for-the-blue-team/"
accessed: 2026-10-16
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# TRISIS Takeaways: Defensive Techniques and Trench-Building for the Blue Team

**Provenance.** Reverse engineers’ technical-talk companion; article read completely.

**Who is behind it.** Industrial-malware analysts at a commercial defense vendor.

## Facts

- Reports unmodified infections of "V10.2 and V10.4" (TRISIS Compatibility). Original reverse-engineering/test result, June 2018; not every firmware version tested. ^f1
- RUN/REMOTE prevent initial infection but "do nothing to stop the attacker if the SIS is compromised" (Post-Exploitation). Original analysis, June 2018. ^f2

## Views

- Authors recommend minimizing PROGRAM periods and preserving logic-download traffic. They caution that protocol signatures and normal user interfaces cannot conclusively exclude controller infection. ^v1

## Summary

The central distinction is temporal: a physical programming restriction helps before compromise, while the implanted authority can survive a later key-position change. Observed compatibility testing is narrower than the authors' expectation that neighboring versions require little modification. The article treats TRISIS as maintained access probably supporting another process-control attack; that inferred combined attack is not reported as completed.

## Methods and limits

Controller/firmware reverse engineering, not a plant consequence experiment. No complete hazardous-demand success rate or measured AI contribution.
