---
type: "source"
kind: "dataset"
title: "Coefficient Giving grants databases and archive"
author: ["Coefficient Giving"]
publisher: "Coefficient Giving"
link: "https://coefficientgiving.org/wp-content/uploads/Coefficient-Giving-Grants-Archive.csv"
tier: 2
accessed: "2026-10-18"
areas: ["The field"]
topics: ["AI safety funding series and accounting"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Coefficient Giving grants databases and archive

**Provenance.** Official historical CSV, located through the EA Grants Database's sourcing documentation, and [official publication policy](https://coefficientgiving.org/grant-publishing-process/). Direct helper requests returned 403; the CSV and policy were recovered through r.jina.ai. Read the CSV header and inspected its structure and selected dated records, not every grant narrative. Current [Navigating Transformative AI](https://coefficientgiving.org/funds/navigating-transformative-ai/) database was also inspected. No verified annual safety total was computed in this lane. The old /grants and /grants-archive addresses failed.

**Who is behind it.** The funder itself (formerly Open Philanthropy), publishing selected grant information. Strong authority on its own records, but publication delays and deliberate omissions prevent the public listing from being a complete internal accounting ledger.

## Facts

- The CSV's exact header is "Grant,Organization Name,Focus Area,Amount,Date,Details" (first CSV row). It supports grouping dated records by year and focus area, not paid instalments: it has no payment date/status field. Original official dataset, accessed 2026-10-18. ^f1
- The policy says each fund database features "the vast majority of grants" and that entries usually appear "within a few months" (Our Process for Publishing Grants, opening paragraphs). Some sensitive grants are not made public. These are publication-coverage qualifications, not adjustment factors. ^f2
- The same policy says "Some entries group similar grants together" and may include contracts for "grant-like" purposes (paragraph 2). Thus rows need not equal grant agreements, and a count of rows is not necessarily a count of awards. ^f3
- Historical summaries were produced "From 2012 through mid-2025" (paragraph 3); contemporary listings are distributed across fund pages. An archive-only query can miss newer records. Source has no stated publication date; accessed 2026-10-18. ^f4

## Views

- Coefficient presents the disclosure policy as balancing transparency with grantee safety, privacy and effectiveness (policy, paragraph 1). Its public database should therefore be read as disclosed records, rather than assumed to exhaust internal commitments. ^v1

## Summary

The archive offers structured historical grant amounts, dates, recipients, focus areas and descriptive details. It is an appropriate primary input for a historical nominal-dollar series if the researcher freezes a snapshot and states exact inclusion filters. The publication policy is essential documentation: entries lag approvals, some are combined, some contracts are included, and some sensitive records are never published. Current fund pages and the archive should not be treated as independent grant streams.

The old Potential Risks from Advanced AI category is broader than the later Technical AI Safety team. Navigating Transformative AI and Global Catastrophic Risks Opportunities likewise do not automatically constitute mutually exclusive technical-safety spending categories. Transfers to regrantors require a rule about whether to attribute money to the original donor or final allocator. Multi-year grant principal belongs to the listed award date unless explicitly amortized; the CSV does not establish when cash reaches recipients or when they spend it.

Coefficient's September 2026 internal commitment totals and its 2025 CEO letter provide complementary measures, not replacement values for database rows. The September article already has a read-only shared source note, so the newly read internal accounting explanation is recorded in this lane's log.

## Key numbers

Six CSV columns (^f1); no new authoritative AI-safety annual total claimed here. See [[2025 Letter from the CEO - Coefficient Giving]] for the funder's narrower TAIS series.

## Methods and limits

Freeze access date; preserve original focus labels; merge archive/current records before aggregation; distinguish contracts, regrants and multi-year awards; do not infer payments. The Jina CSV wrapper's Last-Modified timestamp is not the dataset's coverage end or an article issue date.

## 2026-10-19 addition — codex-1 — gpt-6 (Codex)

**Provenance.** Read the current [Navigating Transformative AI fund database](https://coefficientgiving.org/funds/navigating-transformative-ai/) through its r.jina.ai rendering after a direct 403, inspecting the specific MATS record, not every grant. This is a further observation of the existing database source, not a second dataset note.

- The official current database lists MATS Research, “Compute for AI Safety Research”, May 2026, $100,000 (Featured Grants, MATS Research entry). Exact source excerpt: "Compute for AI Safety Research". Original funder-disclosed record, accessed October 19, 2026. This establishes a named nonprofit safety-compute grant amount/date, not a payment date, recipient spending, accelerator type, grant duration or GPU-hours consumed. ^c1-20261019-compute-f1

**Limits.** The record does not disclose compute vendors, eventual users or outputs. It may overlap the fund's programme-level totals and should not be added to them. The separate [[Coefficient Giving technical AI safety RFP - compute and API expenses]] records a historical 2025 application route, not an open 2026 round or additional realized compute.
