---
type: "source"
kind: "post"
title: "An Overview of the AI Safety Funding Situation"
author: ["McAleese, Stephen"]
issued: "2023-07-12"
publisher: "EA Forum; LessWrong crosspost"
link: "https://forum.effectivealtruism.org/posts/XdhwXppfqrpPL2YDX/an-overview-of-the-ai-safety-funding-situation"
tier: 1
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

# An Overview of the AI Safety Funding Situation

**Provenance.** Read both live crossposts, the linked [funding spreadsheet](https://docs.google.com/spreadsheets/d/1C_QDlzZynG00u7XVHy91Tii9qOl-dk8KtxiYcrd_ZYc/edit) as CSV, and every code cell and saved textual output of the linked [notebook](https://drive.google.com/file/d/1zYOlgh3XYb6lyQqS0OdLuMJoCb2i_SEW/view). Retrieved 2026-10-18 through fetch-source. The 2023 article was updated in January 2025; this note describes that live edition, not a recovered July 2023 snapshot. Other version: [LessWrong](https://www.lesswrong.com/posts/WGpFFJo2uFe5ssgEb/an-overview-of-the-ai-safety-funding-situation). No later separate funding edition was located. The two September 2025 workforce crossposts are another work, [[AI Safety Field Growth Analysis 2025]].

**Who is behind it.** McAleese is an individual software engineer interested in AI safety, rather than a funder reporting audited accounts. He explicitly prioritizes advanced-AI existential risk over near-term ethics concerns. The article mixes original aggregation and judgmental estimates with funders' records. No study funding disclosure found.

## Facts

- The live post states it was "updated in January 2025 to reflect all available data from 2024" (opening). Its scope excludes near-term labour, fairness, privacy, ethics and disinformation work and is focused on advanced-AI risks. Original scope statement, retrieved 2026-10-18. ^f1
- Its graph aggregates named funders and says it "excluded the grants from Open Phil to LTFF" to avoid double counting (Overview of global AI safety funding). The post explains that large multi-year grants produce year-to-year variation. This is grant-date aggregation, not annual recipient expenditure or a verified payment series. Original method; other intermediary overlaps are not systematically reconciled in the visible notebook. ^f2
- The linked spreadsheet is headed "Year,Open Philanthropy,SFF,FTX Future Fund,LTFF,NSF SLES,AI Safety Fund,Superalignment Fast Grants,FLI,Manifund,Other,Total" (CSV header). Its exact reported dollar cells are transcribed below; blank cells mean blank, not confirmed zero. Source values, accessed 2026-10-18; each row/column was checked in the CSV. ^f3
- The article says Open Phil spent "about $46 million" in 2023 (Open Phil section). Notebook cell 6 saves $45,805,515, while the live spreadsheet gives $69,862,008 for 2023. The notebook's Open Phil filter is exactly `focusarea == 'Potential Risks from Advanced AI'`; years come from the grant date, with no amortization. Thus the prose, saved notebook and updated spreadsheet are different data vintages, not interchangeable totals. Original material, retrieved 2026-10-18; no rerun of upstream inputs. ^f4
- Notebook cells 24–29 classify LTFF descriptions using token keywords including "ai", "safety", "value" and "learning", calculate the fraction of **grant counts** matching, then apply that fraction to total dollars chosen from payout reports, graphs, a newsletter and database. The 2023 multiplier is 0.65; saved output is $4,335,500. The spreadsheet instead records $4,000,000 in each of 2023 and 2024. These are estimates, not itemized AI-only paid totals. ^f5
- SFF notebook cell 12 parses all dollar amounts in a field and returns `max(numbers)`; e.g. the saved GovAI row "$116,000 ($315,000)†" becomes $315,000. The AI-only input is a separately curated CSV; its selection rule is not implemented in the notebook. This parsing does not itself distinguish base recommendations from matching conditions. Saved 2023 SFF AI sum is $29,774,856 (cells 15–17). Original method inspected, not an independently verified paid ledger. ^f6
- The FTX discussion estimates "about $32 million" through August 2022 but warns grants may not have been fulfilled (Overview; FTX Future Fund). The spreadsheet puts $32,573,000 in 2022. This is neither a verified net-of-clawback payment total nor a recurring annual fund. ^f7

## Views

- McAleese regards the broad estimate as conservative because some small, academic, individual and industry spending is omitted (Overview). However, the updated spreadsheet does contain named NSF, AISF, Superalignment, FLI and Manifund columns; the older prose's exclusions should not be assumed to describe every updated column. ^v1
- He estimates industry safety-team costs at $32m annually, range $19m–$54m, using estimated team sizes, salaries and roughly twice-salary overhead (For-profit companies). This is a staffing-cost model outside the philanthropic graph, not external grantmaking or a measured company expenditure series. ^v2

## Summary

This is a useful early cross-funder reconstruction, with unusually inspectable spreadsheet and notebook links. It separates a principal grantmaking chart from rough academic and industry estimates, and recognizes regranting and multi-year grant timing. Its live January 2025 update supplies a 2014–2024 table, but the body and notebook still retain earlier numbers. The spreadsheet therefore establishes what the author currently displays, while the saved notebook establishes an earlier computational route. Neither validates the other automatically.

Open Phil uses a cause-area label that includes governance and other advanced-AI work; it is not the later narrowly defined Technical AI Safety team budget. LTFF's AI fraction is particularly uncertain: a fraction of grant counts is used as a fraction of money, and several historical total sources are reconciled by judgment. Broad keyword matching can both miss relevant projects and select unrelated descriptions. SFF's maximum-dollar parser discards the distinction between base amounts and conditional matches. FTX commitments may never have become net payments. The unspecified Other column is another judgmental component.

Do not splice these numbers directly onto contemporary funder commitments, paid invoices, or recipient budgets. There is no technical-versus-governance dollar split, comprehensive inflation treatment, or fully reconciled intermediary network. The displayed totals are nominal dollars associated with year labels, with programme commitments and estimated allocations mixed in later columns.

## Key numbers

Dollar values exactly as in the retrieved spreadsheet; abbreviated headings retain its funder identities. A dash represents an empty source cell.

|Year|Open Phil|SFF|FTX|LTFF|NSF SLES|AISF|Superalignment|FLI|Manifund|Other|Total|
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|2014|0|—|—|—|—|—|—|—|—|500,000|500,000|
|2015|1,186,000|—|—|—|—|—|—|—|—|10,000,000|11,186,000|
|2016|6,563,985|—|—|—|—|—|—|—|—|500,000|7,063,985|
|2017|43,222,473|—|—|10,000|—|—|—|—|—|1,500,000|44,732,473|
|2018|4,270,392|—|—|500,000|—|—|—|—|—|1,800,000|6,570,392|
|2019|63,343,500|590,000|—|660,000|—|—|—|—|—|1,000,000|65,593,500|
|2020|15,846,513|3,498,000|—|605,000|—|—|—|—|—|1,000,000|20,949,513|
|2021|82,804,112|9,447,000|—|2,000,000|—|—|—|—|—|40,000,000|134,251,112|
|2022|74,876,053|10,138,000|32,573,000|6,000,000|—|—|—|1,000,000|—|1,000,000|125,587,053|
|2023|69,862,008|29,774,856|—|4,000,000|5,000,000|—|—|5,000,000|1,500,000|1,000,000|116,136,864|
|2024|63,574,630|13,215,756|—|4,000,000|10,000,000|3,000,000|9,895,000|5,000,000|1,500,000|1,000,000|111,185,386|

## Methods and limits

The table is the author's aggregation, not this lane's reconciled estimate. Underlying published grants, programme plans and speculative amounts differ in financial status. The notebook ends with 2023 analysis and does not reproduce the 2024 sheet. We inspected code and saved outputs without executing Python, resolving all upstream records, or validating the moving-average formula. The sheet's average column still says three years, while an author reply discusses four-year smoothing; do not treat that curve as another annual observation.
