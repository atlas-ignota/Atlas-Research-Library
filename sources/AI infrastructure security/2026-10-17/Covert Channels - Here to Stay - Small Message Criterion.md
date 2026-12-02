---
type: "source"
kind: "paper"
title: "Covert channels-here to stay?"
author: ["Moskowitz, Ira S.","Kang, Myong H."]
issued: "1994"
publisher: "Proceedings of COMPASS'94 - 1994 IEEE 9th Annual Conference on Computer Assurance"
link: "https://doi.org/10.1109/CMPASS.1994.318449"
doi: "10.1109/cmpass.1994.318449"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Covert channels-here to stay?

**Provenance.** DOI verified; full names/date from NRL reprint cover. [Reprint](https://faculty.kfupm.edu.sa/COE/mimam/Papers/94%20Covert%20channels%20-%20here%20to%20stay.pdf), July 7, 1994, corrects two published typos. Text extraction is corrupt; visually read cover, §4 and §§5–6, not the entire paper. Full text needs OCR.

**Who is behind it.** NRL researchers, also developing the Pump they discuss. Mathematical proposal, not an accreditation rule.

## Facts

- A zero-asymptotic-capacity construction still sends "a 4 bit message in 15 ticks" (§4, p.239). Original theoretical example, 1994; ticks are abstract units. ^f1
- The criterion uses message length, time and "fidelity of transmission" (§4, p.239). Original proposal, 1994. ^f2

## Views

- Moskowitz and Kang require finite-message tolerance alongside capacity; an initial burst can disclose useful information despite zero limiting rate (§4). No universal tolerated triple is supplied. ^v1

## Summary

Asymptotic throughput misses short valuable disclosures. Their small-message criterion adds length, deadline and fidelity. Pump parameters are proposed as adjustable controls (§5.2), without an accreditation acceptance test.

## Key numbers

4 bits/15 ticks; hypothetical capacity zero.

## Methods and limits

Analytical examples, not measured products.
