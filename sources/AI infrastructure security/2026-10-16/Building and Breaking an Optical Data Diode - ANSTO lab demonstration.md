---
type: "source"
kind: "paper"
title: "Building and Breaking the Protection Provided by an Optical Data Diode Using Spare Parts"
author: ["Hewes, Mitchell","Gleeson, Daniel","Donovan, Ben"]
issued: "2015-06-04"
publisher: "International Conference on Computer Security in a Nuclear World; author-hosted text"
link: "https://blog.mitcdh.au/posts/breaking-data-diode/"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Cross-domain channel assurance and deployment"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Building and Breaking the Protection Provided by an Optical Data Diode Using Spare Parts

**Provenance.** Author says this is a verbatim adaptation of the accepted/presented conference paper. Read lab construction, attack and conclusion sections via parallel reader; note author rechecked the conclusion. A demonstration motivated by ANSTO/OPAL monitoring, not an incident report.

**Who is behind it.** Nuclear-facility security practitioners demonstrating limitations of their own lab setup. No certified commercial product was tested and no real OPAL compromise was reported.

## Facts

- Their demonstration introduces input through a concealed GSM/USB HID "covert device" and uses the permitted diode path for output (§§4–5). Original 2015 lab account; a separate inbound communications/peripheral path, not reversal of the optical link. ^f1
- Authors acknowledge this vector "would apply to completely air gapped systems" (§5). Original 2015 scope qualification. ^f2

## Views

- They characterize the diode guarantee as protecting "a single link" and recommend physical/device controls and security practices alongside it (§6). Authors' engineering assessment; no comparative effectiveness estimate. ^v1
