---
type: source
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Secure deletion, key retirement and recovery tests"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Remembrance of data passed: a study of disk sanitization practices"
author: ["Garfinkel, Simson L.","Shelat, Abhi"]
issued: "2003-01"
publisher: "IEEE Security \u0026 Privacy"
link: "http://dx.doi.org/10.1109/MSECP.2003.1176992"
doi: "10.1109/msecp.2003.1176992"
tier: 2
---

# Remembrance of Data Passed

**Provenance.** Original IEEE article, pp.17–27, downloaded from [Garfinkel's author-hosted PDF](https://simson.net/clips/academic/2003.IEEE.DiskDriveForensics.pdf). Read its experiment, findings, interpretation and contextual examples; DOI helper verified title and bibliography, with full author names restored from the byline. The 2004 USENIX presentation is a later presentation, not a second independent study. IEEE copyright is stated; no open redistribution licence was established, so no full-text copy was made.

**Who is behind it.** MIT graduate researchers in security/cryptography and theory; Garfinkel also wrote security books. Academic original experiment. The acknowledgments name academic advisers and reviewers; no commercial study funder is stated.

## Facts

- They acquired 158 secondary-market drives "between November 2000 and August 2002" through used-computer sellers, businesses, consolidators and eBay (Our experiment, p.24). Original measurement window. ^f1
- Of 129 successfully imaged drives, twelve were zero-filled and sanitized: "12 (9 percent)" (Initial findings, p.24). Original result. Denominator is readable/imaged drives, not all 158 purchased; 83 had mountable FAT filesystems. ^f2
- Actual recovery included personal letters and corporate records; the list includes "Love letters" (Recovered data, p.25). Original observed disclosure to the researchers, rather than merely an inference from unwiped sectors. ^f3
- The credit-card scanner used numerical patterns and checksums, then inspected context; no transaction authorization validated the numbers. Drive 134 held 2,868 candidate numbers; drive 21 held 3,722, "some of them repeated" (pp.25–26). Original recovery; these are not distinct valid cards or fraud victims. ^f4

## Views

- The authors call their statistics "necessarily qualitative, not quantitative" (p.26), because the sample is tiny relative to retired-drive flows. They recommend routine sanitization tools, organizational policy, user training and encryption; the forecast of eventual exploitation is not evidence it occurred. ^v1

## Summary

This foundational study bought used drives and actually examined their contents, moving beyond anecdotes about disposal. The researchers made block images before analysis, mounted recognizable filesystems, and inspected allocated, deleted and unallocated data. Most successfully imaged drives were not fully zeroed. Simple deletion and then-common formatting left recoverable material.

Their recovered documents demonstrate confidentiality loss to new purchasers. Card-number results require special care: pattern matching and financial-log context support identification, but they did not test the payment network, and duplicates are explicitly present. The widely repeated figure of thousands of card numbers should not become a count of verified live accounts.

The study does not measure time from each owner's retirement to recovery, later criminal use, or modern SSD sanitization. Its acquisition window dates collection, not each disk's disposal. Several historical incidents in the introduction repeat journalism; they are not added to this experiment's population.

## Key numbers

- 158 purchased; 129 imaged; twelve fully zeroed; 83 mountable (p.24).
- 2,868 and 3,722 candidate card numbers on two identified drives (pp.25–26); duplicates and lack of authorization checks prevent a unique-valid-card total.

## Methods and limits

Convenience purchases, mixed condition, old magnetic drives, limited initial analysis and no longitudinal victim follow-up. Original qualitative caution is stronger than many later prevalence headlines.
