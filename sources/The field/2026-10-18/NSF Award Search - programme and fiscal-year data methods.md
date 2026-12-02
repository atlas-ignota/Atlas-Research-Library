---
type: "source"
kind: "webpage"
title: "Award Search Overview"
author: ["National Science Foundation"]
publisher: "National Science Foundation"
link: "https://www.nsf.gov/funding/award-search"
tier: 2
license: "Award data, including abstracts, public domain per source"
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

# Award Search Overview

**Provenance.** Read the official Award Search Overview, especially programme lookup, exports and copyright. Found while seeking a repeatable historical SLES award series. The linked active-awards search and API were identified but no complete award extraction was obtained.

**Who is behind it.** NSF documents its own award database. Authoritative for search behavior and official records; it is not a predefined AI-safety budget series. The analyst still chooses programmes, statuses and years.

## Facts

- The database covers NSF-funded projects "since 1989" (opening). NSF recommends exact programme names or codes for accurate programme selection (Advanced Search tips). Original database documentation, accessed 2026-10-18. ^f1
- It permits "Export up to 3,000 results immediately in CSV, XML, Excel or text formats" and bulk XML files for each fiscal year, "from Oct. 1 to Sept. 30" (Exporting results). A calendar-year comparison requires a deliberate date rule. ^f2
- The copyright section says "Award data posted on the NSF website, including award abstract text, is in the public domain". Resulting papers and proceedings retain publisher copyright (Copyright). ^f3
- SLES's official programme browse link uses programme element `248Y00` and `ActiveAwards=true` ([linked query](https://www.nsf.gov/awardsearch/search-results?ActiveAwards=true&BooleanElement=Any&BooleanRef=Any&ProgEleCode=248Y00)). This parameter selects active awards; historical extraction must check closed awards too. Original link observation as of retrieval, not a completed award tally. ^f4

## Views

- NSF considers exact programme-code/name searches the most accurate way to isolate a programme (Advanced Search tips). That is a search recommendation, not validation that every selected project belongs in an existential-risk safety total. ^v1

## Summary

This documentation provides a practical primary route from programme announcements to historical award records. It supports programme-code filtering, date fields, downloadable results and fiscal-year bulk files. The programme's advertised browse link is not automatically a complete historical census: an active-only parameter can discard finished projects. Very large result sets also require bulk downloads or carefully disjoint queries because immediate export is capped.

A reconstruction must state whether it groups award start dates, award amendments or fiscal-year reporting files. Award principal, multi-year duration and payments are distinct. The documentation alone supplies no AI-only classifier and no treatment of mixed public/philanthropic finance. It enables a later audit rather than establishing a new amount here.

## Key numbers

Coverage since 1989; immediate export cap 3,000; fiscal year October 1–September 30 (^f1–f2). SLES programme code 248Y00 (^f4).

## Methods and limits

Method documentation read, not a reconstructed complete award series. Exact programme code improves selection but does not solve scope, donor attribution or cash-year accounting.

## 2026-10-18 — codex-2 — gpt-6: completed award extraction

The later academic-programme pass recovered actual records through the original Research.gov API. Its documented query parameter is **ProgEleCode**; returned records use **progEleCode**. The exact programme-code query returns 32 records, but comparison with the original announcement and a wildcard SLES title query recovers two more early awards coded 760700. See [[NSF SLES award records and reported publications - October 2026]] for all 34 selected IDs, associated-publication metadata, query details and financial discrepancies. This supersedes the original pass's incomplete-extraction limitation, without creating a reconciled spending series. Original [API documentation](https://resources.research.gov/common/webapi/awardapisearch-v1.htm) and original records read in this session. ^c2-academic-20261018-api1
