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
title: "The 2006 Analysis of Information Remaining on Disks Offered for Sale on the Second Hand Market"
author: ["Jones, Andy","Valli, Craig","Sutherland, Iain","Thomas, Paula"]
issued: 2006
publisher: "Journal of Digital Forensics, Security and Law"
link: "http://dx.doi.org/10.15394/jdfsl.2006.1008"
doi: "10.15394/jdfsl.2006.1008"
tier: 2
license: "CC BY-NC 4.0 (publisher repository)"
---

# The 2006 analysis of information remaining on second-hand disks

**Provenance.** Original article, pp.23–36, from the ECU repository copy mirrored by [Semantic Scholar](https://pdfs.semanticscholar.org/ad4a/36eaf2b53959485966e253c339a15d5b73be.pdf); publisher/ECU direct downloads returned 403. DOI verified against [publisher record](https://commons.erau.edu/jdfsl/vol1/iss3/2/). Read research design and findings; Table 2 was visually checked because it conflicts with the prose.

**Who is behind it.** BT security researcher Andy Jones and researchers at Edith Cowan and Glamorgan. BT and disposal firm Life Cycle Services sponsored the research (p.24). Sponsorship matters: the paper says the earlier 2005 sample included sponsor-seeded blank disks (p.26).

## Facts

- Researchers bought disks in 2006 through auctions, computer fairs and eBay, supplied "blind" to analysts and imaged before analysis (§2, p.25). The country populations are UK 200, Australia 53, Germany 40 and North America 24 (§4/Table 2). Original study design; populations are purchased drives, not victims. ^f1
- Actual recovered corporate material included "payroll information" and network configurations from an automotive company (p.30). Original purchaser recovery, without a later misuse study. ^f2
- UK narrative gives 82 unreadable and 37 wiped, whereas Table 2 gives 87 and 55; German narrative gives 29 unreadable/five wiped versus Table 2's 30/four (§4, pp.27–29). Table 2 heading is "A comparison of the results". Original internal inconsistency, checked visually; this note does not choose a preferred aggregate rate. ^f3

## Views

- Authors advocate stronger disposal practice and continued monitoring, acknowledging that early country samples may not represent the overall situation (p.30). Their prevention argument rests on readable sensitive records, not demonstrated downstream crime. ^v1

## Summary

This later multicountry purchasing study independently found sensitive corporate and personal data using ordinary forensic tools. Its main contribution is replication across markets. Its inconsistent narrative and table counts prevent a trustworthy pooled failure or recovery percentage; later works repeating Table 2 are not independent measurements.

## Key numbers

- Purchased country samples: 200, 53, 40 and 24.
- Conflicting unreadable/wiped counts are preserved above rather than pooled.

## Methods and limits

Blind image analysis; convenience market purchases. No disposal-to-discovery dates or verified criminal exploitation. Sponsors and the seeded earlier baseline complicate claims of year-to-year improvement.
