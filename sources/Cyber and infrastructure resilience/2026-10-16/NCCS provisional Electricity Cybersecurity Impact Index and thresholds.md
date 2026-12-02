---
type: source
kind: report
title: "Provisional Electricity Cybersecurity Impact Index (ECII)"
author: ["ENTSO-E","EU DSO Entity"]
publisher: "ENTSO-E; EU DSO Entity"
link: "https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Network%20codes%20documents/NCCS/Provisional%20ECII.pdf"
accessed: 2026-10-16
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity cyber-risk regulation and implementation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NCCS provisional Electricity Cybersecurity Impact Index and thresholds

**Provenance.** Joint provisional methodology and its [supporting rationale](https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Network%20codes%20documents/NCCS/Supporting%20document%20provisional%20ECII.pdf), found in ENTSO-E’s NCCS deliverables. Both read in full. No publication date is printed in the editions read; the regulation’s deadline is not used as an issue date. NCCS provisional Electricity Cybersecurity Impact Index and thresholds - Full text contains both documents.

**Who is behind it.** ENTSO-E represents transmission system operators; the EU DSO Entity represents distribution operators. They have statutory drafting roles and direct operational expertise, alongside member interests in proportionate scope and implementation costs. This is guidance for provisional identification, not an approval decision or an entity list.

## Facts

- The legal-status statement is explicit: “They are not legally binding” (Article 1(3), PDF p.3). The final ECII from the Union-wide assessment replaces these provisional indices after approval (Article 1(4)). As of the undated edition accessed 2026-10-16; original guidance. ^f1
- Different activities use different power proxies: “The maximum DSO load over the previous year” for DSOs; the highest previous-year load, generation, imports or exports for TSOs; summed generating capacity for producers; and total charging capacity for charging-point operators (Article 3, Table 1, PDF pp.5–6). Original recommendations. Table 1 row and column labels checked in the downloaded PDF’s layout-preserving extraction. ^f2
- Illustrative country thresholds are Germany/France high 1,500 MW and critical 3,000 MW; Ireland 500/700 MW; Malta 250/250 MW (Article 5, Table 2, PDF p.8, headed “Provisional thresholds”). Same as-of basis; original recommendations. Named rows and high/critical columns checked with layout-preserving extraction; the browser screenshot tool returned no image, so no rendered-page verification is claimed. ^f3
- Process assessment considers power controlled or affected and assumes an attack “successfully bypasses the preventive measures” (Article 4(2)(b), PDF p.7); selected TSO frequency, voltage, reserve and black-start processes also use direct impact metrics. Original guidance; this is a scoping counterfactual, not an assertion that every protection is bypassable. ^f4

## Views

- The joint supporting document derives the high threshold from national frequency-restoration reserves and the critical threshold from synchronous-area frequency-containment reserves: incidents exceeding the latter may exhaust the area’s stabilising capacity (§4.1, p.6). Public reserve data or the largest generating unit are proxies, with coarse rounding for stability (§4.2, pp.6–7). This is the authors’ engineering rationale, not a validated blackout prediction. ^v1

## Summary

This provisional index makes consequence-based scoping tractable using information an entity or authority can obtain. It uses several MW measures rather than one global test. The entity-level screening proxy can cover a company’s fleet; the internal-process assessment asks what portion of that power a process can affect. Critical suppliers inherit the highest classification of delegated or outsourced processes.

The accompanying rationale explains why crossing a national reserve threshold can create a need for help from neighbouring systems, while crossing synchronous-area reserves could create wider instability. It estimates reserve quantities using public data and rounds the national high thresholds to a small number of bands. This is a reasoned proxy construction; neither document reports validation against real attacks or counts of identified entities.

The provisional recommendations should not be described as numerical thresholds enacted in Regulation 2024/1366. Their legal-status paragraph and replacement mechanism expressly prevent that reading. The worst-case bypass assumption also belongs to impact assessment: it does not mandate an independent physical protection layer or establish that such a layer would be ignored in every eventual control decision.

## Key numbers

- Table 2 examples, MW high/critical: Germany and France 1,500/3,000; Ireland 500/700; Malta 250/250 (f3).
- Supporting rationale rounds national high thresholds into 250, 500, 1,000 and 1,500 MW bands (§4.2, p.7).

## Methods and limits

Read both originals; checked table alignment using a second, layout-preserving PDF extraction. No actual designation list or final approved ECII was read. Reserve proxies simplify different systems; they do not estimate the probability or duration of physical equipment damage.
