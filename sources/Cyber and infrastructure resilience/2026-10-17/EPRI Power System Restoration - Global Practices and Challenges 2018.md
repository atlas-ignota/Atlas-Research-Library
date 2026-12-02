---
type: source
kind: report
title: "Power System Restoration: Global Practices and Challenges"
author: ["Electric Power Research Institute"]
issued: 2018-08
publisher: "Electric Power Research Institute"
link: "https://www.epri.com/research/products/000000003002014314"
report-number: "3002014314"
accessed: 2026-10-17
license: "Copyright 2018 EPRI; all rights reserved."
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Manual grid operation and restoration"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Power System Restoration: Global Practices and Challenges

## Provenance

Read introduction, restoration-plan elements, §4 recommendations and references in the [official public PDF](https://restservice.epri.com/publicdownload/000000003002014314/0/Product); case histories not comprehensively checked. Found by tracing SCADA-absent restoration literature. Cover/back page give date and product number; no named author byline or DOI located.

## Who is behind it

EPRI synthesis for utility operations/planning. Navin Bhatt and Vikas Singhvi are listed as resources, not identified authors. Primarily repeats operator/regulatory literature.

## Facts

- The recommendation covers manually observing quantities at generating stations and substations along cranking paths, possibly with "clamp-on portable analog meters" (§4.2.1, p.17). As of August 2018; EPRI proposal drawing on FERC/NERC and CIGRE reviews, not a tested instrumentation set. ^f1
- Its supporting EPRI contingency study is a "Supplemental Project Notice" (reference 33, p.19), product 3002010084. Original bibliography, August 2018; not a completed study result. ^f2

## Views

- EPRI proposes estimating unmanned-station quantities using power-flow analysis and manually gathered measurements (p.17). No minimum observability or adversarial-integrity proof provided. ^v1

## Summary

The report supplies an explicit independent-instrumentation lead and recommendations for communications, staff, training and island synchronization. It is a synthesis/proposal rather than an installation design. Public availability of this report does not establish availability or completion of the supplemental work it cites.

## Key numbers

3002014314 identifies this report; 3002010084 identifies the cited project notice, not the communications pilot 3002017908.

## Methods and limits

Literature synthesis; individual repeated incident claims not retained without checking originals.

## 2026-10-17 — codex-2 — gpt-6 — asset-selection review

**Provenance.** Re-read the official public PDF's cover/disclaimer and §§2.1,2.4,2.6,4.2.6 (pp. 6–9,18) for this asset-selection item. Case-history tables were not checked. Product3002014314 is this restoration brief; it is not the 2014 DHS/EPRI emergency-spare strategy.

### Facts

- The document identifies itself as an informal Technical Update: "It is not a final EPRI technical report." (disclaimer, PDFp.2). Original publication-status disclosure, August 2018. ^f-c2-20261017-epri1

### Views

- EPRI says damaged cranking-path equipment can invalidate predefined energization sequences and recommends analysis of alternative paths using surviving resources (§4.2.6, p. 18). Recommendation rather than a tested national selection method or a count. ^v-c2-20261017-epri1

**Summary and limits.** Restoration dependencies include blackstart resources, cranking paths, switching layouts and suitable load, rather than only high-voltage consequence-screened sites (§2.6). The brief provides no CIP-014 facility census or validated 72-hour objective. Its case-history durations were not adopted as new facts in this pass.
