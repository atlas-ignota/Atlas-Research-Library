---
type: "source"
kind: "standard"
title: "EN 50716:2023 — Railway Applications: Requirements for Software Development"
author: ["CENELEC"]
issued: 2023
publisher: "CENELEC; Norwegian Electrotechnical Committee edition"
link: "https://www.nek.no/wp-content/uploads/2025/03/nek-en-50716_2023_en_001.pdf"
report-number: "EN 50716:2023; draft amendment EN 50716:2023/prA1:2026"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Formal verification of industrial and embedded control software"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EN 50716:2023 — Railway Applications: Requirements for Software Development

**Provenance.** Read support-tool clauses6.7.1–6.7.4.12, printed pp.34–36, from the national standards body's original PDF; foreword and AI annex checked. Also read the actual2026 amendment preview through proposed p.4 on [iTeh](https://standards.iteh.ai/catalog/standards/clc/55c17f0b-0254-406e-a3e9-eddddb7d4ff0/en-50716-2023-pra1-2026), text receipt downloads/7dc09f38853bf120.txt. Reseller summaries/FAQs are excluded as evidence for the draft clauses. Copyright reserves "All rights of exploitation" to CENELEC members; no full text made.

**Who is behind it.** CENELEC TC9X, with national publication by NEK; the amendment is committee text distributed for enquiry, not a regulator decision. A standard's force depends on the applicable railway safety/approval regime and project commitments.

## Other versions

The November2023 standard supersedes EN50128 and EN50657; its foreword sets conflicting-national-standard withdrawal for October30,2026. April2026 prA1 is an unadopted clarification proposal in the inspected records, including [NEN's draft listing](https://www.nen.nl/nen-en-50716-2023-ontw-a1-2026-en-350802). Source-language national adoption years differ from the underlying EN year.

## Facts

- T2/T3 selection for SIL1–4 requires fault/mitigation justification, and specified behaviour/use constraints (§6.7.4.2–3, p.35). T3 evidence may use "verification of tool output" (§6.7.4.4(e)). As of2023 standard; original requirements/allowed method. ^f1
- A diverse independent checker may use "different principles"; the same clause also permits validation, suitable operational history and other failure-handling evidence (§6.7.4.4, p.35). As of2023; original assurance alternatives, not automatic credit for a second AI's agreement. ^f2
- Configuration management permits "only justified versions" and each newly used T2/T3 version needs justification (§6.7.4.10–11, p.36). As of2023; original requirements with SIL/Basic-Integrity applicability in Table1. ^f3
- The amendment explicitly says AI/ML can enter "different tool classes" (proposed note after6.7.4.1, p.4). As of April2026 draft; original proposed clarification for T1/T2/T3. ^f4
- The draft says TableA.3 is "not directly applicable to support tools", application-data production or source-code production (proposed7.3.4.14, p.4). As of draft; original limitation on applying runtime-architecture recommendations to generators. ^f5

## Views

- The draft's foreword says it adds informative clarification without new technical requirements. It proposes tracking evolving models, datasets and services and maintaining long-term reproducibility, potentially with local copies and supplier coordination (proposed6.7.4.10, p.4). This is draft guidance; existing version/configuration duties already exist. ^v1

## Summary

Rail software assurance offers an explicit way to avoid trusting an automatic generator: justify its usage and demonstrate that outputs conform or that failures are detected, using methods appropriate to the applicable integrity level. Clause6.7.4.4 includes independent diverse checking. The example for an untrusted compiler requires sufficiently comprehensive testing/checking/analysis of the object code, treatment of code that testing cannot reach, and repetition if compilation occurs again. A superficial review or a successful test run is not equivalent to that complete argument.

The2026 amendment directly addresses confusion about AI. It allows AI/ML techniques in any tool class according to their role and distinguishes support-tool/source-generation usage from the runtime software architecture governed by TableA.3. Consequently the table's AI/ML recommendation should not be reported as a universal prohibition on AI-generated source. None of this establishes acceptance of an actual LLM-produced test or proof by a railway authority.

## Key numbers

- T3 at SIL1–4: §6.7.4.4 output-assurance evidence; T2 and T3 version duties in §6.7.4.10–11 and Table1.
- October30,2026:2023 foreword's withdrawal deadline for conflicting national standards, not the amendment's adoption date.

## Methods and limits

Primary standard clauses and limited original draft preview; proposed AnnexC.3.4/C.3.5 details were not exposed and are not summarized from vendor commentary. No verified regulator project decision found. Full text unavailable for redistribution under the source notice, despite lawful public reading access.
