---
type: source
kind: report
title: "Breaking Forensics Software: Weaknesses in Critical Evidence Collection"
author: ["Newsham, Tim","Palmer, Chris","Stamos, Alex","Burns, Jesse"]
issued: 2007-08-01
publisher: "iSEC Partners"
link: "https://noncombatant.org/publications/iSEC-Breaking_Forensics_Software-Paper.v1_1.BH2007.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Breaking Forensics Software: Weaknesses in Critical Evidence Collection

**Provenance.** Version 1.1 primary technical report, found through forensic-tool vulnerability searches; PDF read.

**Who is behind it.** Commercial security consultants testing other vendors' products.

## Facts
- "EnCase crashes while acquiring certain corrupted NTFS partitions" (§6.2, p.11). Original crafted-evidence test, 2007. ^f1
- Authors explicitly report "we have not found any code execution vulnerabilities" (p.2, footnote 3). Original scope limitation, 2007. ^f2
- TSK's developer "corrected all of the ﬂaws" in 2.09 (§8.2, p.29). Original disclosure account, August 2007; no systematic retest shown. ^f3

## Views
- iSEC recommends adversarial acceptance testing. Guidance disputed the security significance; EnCase fixes were promised for 6.7 (§8.2). ^v1

## Summary
Fuzzed files, filesystems and disk metadata caused crashes, loops and hidden evidence in EnCase and The Sleuth Kit. Different interpretations of NTFS metadata let EnCase omit files visible through Linux. The paper separates observed tool failures from hypothetical workstation takeover.

## Key numbers
- TSK 2.09 fixes reported; EnCase 6.7 fixes prospective (p.29).

## Methods and limits
- Researcher-created inputs against real tools; no field exploitation established. Repairs reported, defence effectiveness not systematically measured. Full text is now linked below under the coauthor-hosted site licence.
