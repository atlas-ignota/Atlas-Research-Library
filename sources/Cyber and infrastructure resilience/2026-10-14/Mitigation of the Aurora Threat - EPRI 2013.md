---
type: source
kind: report
title: "Mitigation of the Aurora Threat Through Protection and Control Engineering Practices"
author: ["Electric Power Research Institute"]
issued: 2013-12-19
publisher: "EPRI"
link: "https://www.epri.com/research/products/000000003002000788"
report-number: "3002000788"
accessed: 2026-10-14
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Aurora vulnerability mitigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mitigation of the Aurora Threat Through Protection and Control Engineering Practices

**Reading boundary: publication confirmed from EPRI's catalogue and public abstract; report body unread. Its identity as the promised Phase II, and its specific mitigation recommendations, remain unverified.**

**Provenance.** Found in the JavaScript data loaded by EPRI's [Historical Deliverables](https://transmission.epri.com/p37_substations/historical_deliverables/) page, [deliverables2.js](https://transmission.epri.com/data/deliverables2.js), entry ID 8053. Read that entry and the public product metadata/abstract supplied to EPRI's website by its GraphQL service on 2026-10-14. The product page is a JavaScript shell in ordinary text retrieval. Neither the 68-page report nor an executive summary was retrieved.

**Who is behind it.** EPRI lists this as a technical update in its Substations program, program 37, year 2013. This is the publisher's own record of its deliverable, authoritative for catalogue identity but not independent validation of mitigation effectiveness. The accessible abstract names no individual authors or funders and attributes its broad mitigation direction to unnamed subject matter experts. The Quanta investigator named in the earlier Phase I report cannot be assumed to have authored this report.

## Facts

- EPRI records a completed publication: product ID 3002000788 has `publishedDate` "2013-12-19" in the product metadata and `status` "Completed" in the products query (public catalogue fields, read 2026-10-14). Original publisher record of a 2013 deliverable, not an inference from National Grid's project plan. ^f1
- The product record identifies the document as "TECHNICAL UPDATE" and gives `pageCount` "68" (product metadata, read 2026-10-14). These are catalogue attributes; the pages were not read. ^f2
- Access is restricted: historical catalogue entry 8053 gives `Public` "No"; current product metadata returns `isPublic: false` and `showLogin: true` (historical catalogue and public product metadata, as of 2026-10-14). The ordinary public-download URL returned HTTP 400; metadata reports no synopsis. These observations establish the access limit encountered, not a confidentiality or redistribution notice. ^f3
- The public abstract says the update "presents the fundamentals of the out-of-synchronism closing" and reviews protection and control methods (abstract, unpaginated, 2013 publication; read 2026-10-14). Original description of report scope, not evidence that a particular device passed testing. ^f4

## Views

- EPRI's abstract attributes to unnamed subject matter experts the direction to "identify and fill the gap" through "protection and control engineering practices" (abstract, unpaginated). It characterizes the report as exploring applicable, economical strategies, but gives no specific preferred circuit, relay technology, setting, comparison result or confidence estimate. This supports the broad direction only. ^v1

## Summary

The useful new finding is that EPRI did publish another Aurora protection and control technical update after its public December 2011 Phase I report. The historical deliverables data and the live public product service agree on the later report's title, product identifier and December 2013 date. The live catalogue also marks it completed. This replaces an entirely unidentified continuation with a concrete report that a later reader can seek through authorized EPRI access.

The available evidence does not establish that this is Phase II. Neither the later title nor its abstract includes a phase designation. EPRI's public Aurora products query returned the 2011 report, this 2013 report, and an unrelated 2020 geomagnetic study; it did not return a separate 2012 Aurora protection product. That is a bounded catalogue search, not proof that Phase II was unpublished or that the 2013 report fulfilled it. National Grid's April 2013 reference to Phase III remains a separate planning record.

The abstract offers no technical recommendation beyond protection and control engineering as a mitigation direction. Specific sync-check, lockout and delay guidance remains attributable to the earlier Phase I text already in the library. It cannot be silently promoted into findings of this later report. The next decisive evidence would be this report's cover, introduction, references and completed strategy chapter, or another original EPRI record explicitly connecting the report to Phase II.

## Key numbers

- 3002000788: later report product identifier (product metadata and historical catalogue; ^f1).
- 19 December 2013: publication date (same; ^f1).
- 68 pages: publisher-listed extent, not pages read (product metadata; ^f2).

## Methods and limits

- Publication search, not an engineering evaluation. Queried EPRI's public `epri_abstract(productId: "000000003002000788", langCode: "en")` and `epri_productsByType(searchText: "Aurora", pageSize: 100, startRecord: 1, langCode: "en")` through `https://apim.epri.com/partner/graphql/v2`, using the website's ordinary public request mechanism. Returned public fields only; no account login, purchase or contact.
- The Aurora query returned three catalogue products, of which two concern generator protection. A separate title search for out-of-synchronism returned no products. This does not establish completeness of historical internal deliverables, withdrawn products or indexing.
- Public-download retrieval failed; searches of EPRI, the title/product ID and investigator/project-phase variants found no openly hosted body. No DOI/arXiv identifier appeared in the records read. Report methods, named authors, phase designation and conclusions cannot be checked from the abstract.
- Preserved public metadata responses and the historical catalogue data in the downloads folder; retrieval details are in the lane log. No full text was made. Tier 2 reflects the report's direct importance to the publication question, with this explicit reading boundary.

## Related works

- [[Mitigation of the AURORA Threat Through Protection and Control Engineering Practice - Phase I]]: public 2011 technical update, product 1021914. Its title uses singular Practice and its cover says Phase I. The 2013 record uses plural Practices. EPRI returned no related-volume or new-version links for either product; the exact relationship beyond subject continuity is unverified.
- [[2012 Electric Research Development and Demonstration Plan - National Grid#^f1]]: April 2013 utility plan naming Phase III, not a publication record for Phase II.

## Full-text availability - 2026-10-14

No openly accessible report body recovered: the product and legacy abstract routes yield only a JavaScript shell, the ordinary EPRI public-download endpoint returns HTTP 400, and title/product-ID searches found no author or publisher copy. Catalogue metadata remains available; the report body is unread.
