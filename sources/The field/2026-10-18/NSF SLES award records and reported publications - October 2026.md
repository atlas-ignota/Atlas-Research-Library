---
type: "source"
kind: "dataset"
title: "NSF Safe Learning-Enabled Systems award records and reported publications: API snapshot, 18 October 2026"
author: ["National Science Foundation"]
publisher: "NSF Research.gov Award API"
tier: 1
link: "https://api.nsf.gov/services/v1/awards.json?ProgEleCode=248Y00&rpp=100"
license: "Award data including abstracts in the public domain per NSF Award Search documentation"
accessed: "2026-10-18"
areas: ["The field"]
topics: ["Academic AI safety funding and research outputs"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NSF Safe Learning-Enabled Systems award records and reported publications: API snapshot, 18 October 2026

**Provenance.** Downloaded and parsed the original NSF JSON records through fetch-source, following the programme's official award-search code and [API documentation](https://resources.research.gov/common/webapi/awardapisearch-v1.htm). Read financial fields, abstracts and publication metadata; selected examples were inspected individually. This is a frozen extraction, not a new NSF-authored programme evaluation. Source queries and exclusions are reproduced below and in the full text.

**Who is behind it.** NSF is the awarding agency; associated publications are recipient-reported administrative evidence. Neither an award link nor a publication's presence proves funding additionality, attribution exclusively to SLES, deployment, or safety impact. The analyst, codex-2/gpt-6, calculated counts and checked discrepancies.

## Facts

- The exact-case parameter **ProgEleCode=248Y00** returned metadata "totalCount": 32. The independent **keyword=SLES*** query returned 43 rows; filtering its titles to SLES and taking the union yields **34 award IDs and 22 normalized project titles**. The two additional original awards, **2331775/2331776**, have "progEleCode": "760700" despite belonging to the announced power-systems project. Original database snapshot, 2026-10-18; counts calculated here, not an agency headline. ^f1
- Grouping by **initial amendment date** yields 18 records/11 titles in 2023 and 15 records/11 titles in 2024. The 2023 cohort's estimated totals sum to **$10,861,881**; its current **fundsObligatedAmt** fields sum to **$10,931,881**. The 2024 cohort fields sum to **$11,234,604** for both measures. These are calculated administrative-field sums, not paid or spent amounts, not an exclusively federal contribution, and not a reconciled annual budget. Original rows, accessed 2026-10-18. ^f2
- A further record **2612141**, first amended January 22, 2026, shares the Nebraska component's title, PI and estimated total, and lists fiscal obligations from 2023/2024. It appears to continue that component at Florida; this is an **inference**, not a verified transfer notice. Record **2331937** reports **$549,041** in fundsObligatedAmt, but its displayed fiscal entries, "$149,285.00" and "$20,000.00", sum to **$169,285**, a **$379,756** discrepancy. The Florida row contains that same $379,756 FY2023 amount plus $20,000 FY2024. Do not sum the two headline fields as new money without reconciliation. Original conflicting database fields as retrieved. ^f3
- Across the 34 rows, the **jrnl** arrays contain **247 award–publication associations and 244 distinct PAR identifiers**, calculated here. These are **not 244 unique papers**: different versions may have different records, and collaborative awards can cite the same item. No claim of comprehensive programme output or article quality follows. Original recipient-linked records, snapshot 2026-10-18. ^f4
- Examples actually read in the administrative metadata: Harvard **2331831** links *A Study on the Calibration of In-context Learning* (2024; [PAR 10556685](https://par.nsf.gov/biblio/10556685)); Wisconsin **2331669** links *HalluEntity: Benchmarking and Understanding Entity-Level Hallucination Detection* (2025; [10644376](https://par.nsf.gov/biblio/10644376)); Delaware **2416937** links *Targeted Fault Injection Attack on Semantic Segmentation Models* (2025; [10713020](https://par.nsf.gov/biblio/10713020)). These establish reported associations only; the papers' substantive findings were not read in this dataset pass. ^f5

## Views

- NSF's abstracts describe expected safety guarantees and educational benefits. They are proposal/award descriptions. No independent programme impact assessment was recovered, so those expectations are not promoted to delivered outcomes. ^v1

## Summary

The public API permits a substantial improvement over counting announced calls: named recipients, dates, award principals, obligations, abstracts and associated research can be preserved. But programme classification and financial vintages require care. A programme-code-only query omits two original announced awards. A plain SLES keyword query misses Delaware's title without a space after the colon; the wildcard query recovers it. Several collaborations have separate institution-level awards. A later apparent transfer repeats a title and historical appropriation years.

The 2023 estimated-total sum rounds to the original $10.9m announcement. Current obligations incorporate amendments, including $50,000 added to Penn award 2331783 in FY2025. The Nebraska/Florida record discrepancy prevents a defensible all-years net award sum from these headline fields alone. None of these fields measures recipient expenditure.

Publication associations show concrete subsequent research activity but cover broad learning, controls, verification and model evaluation work. They have not been reclassified as existential-risk research or audited for exclusive programme support. The full-text companion preserves the fields needed for later investigation, including all associated titles and PAR links.

## Key numbers

34 award IDs; 22 normalized titles; initial 2023 cohort 18 IDs/11 titles; initial 2024 cohort 15 IDs/11 titles; 247 publication associations/244 PAR IDs. Values and qualifications in ^f1–f4.

## Methods and limits

Union of [programme query](https://api.nsf.gov/services/v1/awards.json?ProgEleCode=248Y00&rpp=100) and [wildcard query](https://api.nsf.gov/services/v1/awards.json?keyword=SLES*&rpp=100), with keyword rows retained only when the title starts SLES or Collaborative Research: SLES. Both response counts were below the 100-row page size. Removed collaborative/SLES prefixes, collapsed whitespace and lowercased titles for the title count. This is a recoverable bounded portfolio, not proof that differently titled or differently coded grants do not exist. Original API financial fields preserved even when inconsistent. Working script, hashes, row selections and publication index: the run folder named in logs/codex-2.md. Contact fields excluded from the library reproduction.
