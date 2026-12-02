---
type: source
kind: legislation
title: "18 U.S.C. §1030: Fraud and related activity in connection with computers"
author: ["United States Congress"]
issued: 1984-10-12
publisher: "U.S. Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/html/USCODE-2024-title18-partI-chap47-sec1030.htm"
report-number: "18 U.S.C. §1030; 2024 Code edition"
accessed: 2026-10-12
tier: 1
areas: ["AI infrastructure security"]
topics: ["Legal authorities to take down a rogue AI deployment", "Botnet and malware takedowns"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 18 U.S.C. §1030: Fraud and related activity in connection with computers

**Provenance.** Operative CFAA provisions and amendment history read from GPO, with current OLRC indexed text checked. Direct current OLRC pages returned maintenance/errors; the indexed edition was current to September 2026.

**Who is behind it.** Binding federal legislation. The title includes fraud, but several offences have no fraud element.

## Facts
- Section 1030(a)(2)(C) covers intentional unauthorized/excess access obtaining "information from any protected computer"; §1030(a)(5)(A–C) separately covers unauthorized damage with differing mental-state and loss requirements. Original statute; 2024 edition, checked 2026-10-12. ^f1
- Damage includes "any impairment to the integrity or availability" of data/program/system/information (§1030(e)(8)); protected computers include interstate/foreign-commerce or communication computers (§1030(e)(2)(B)). No Defense Department target is necessary for that definition. Original law; same date. ^f2
- Section 1030(g) allows a person suffering damage/loss to seek "injunctive relief or other equitable relief", provided one of §1030(c)(4)(A)(i)(I–V)'s factors holds. Subsection (f) preserves already-lawful investigative/protective/intelligence conduct; (i–j) supply forfeiture provisions. Original law; same date. ^f3
- Amendment history lists "2020" as its latest substantive amendment: election systems were added to protected computers and definitions (Pub. L. 116–179). Section (a)(6) still requires intent to defraud. The [current indexed OLRC text](https://uscode.house.gov/view.xhtml?edition=prelim&f=&fq=&hl=false&num=0&path=&req=%28title%3A18+section%3A1030+edition%3Aprelim%29) also lists this amendment; no enacted general post-2014 botnet injunction expansion was found. Original legislative record; checked 2026-10-12. ^f4

## Views
No policy forecast. Application to a particular autonomous system requires separate legal analysis.

## Summary
The CFAA already offers non-fraud hooks. Unauthorized information acquisition and unauthorized damage are distinct from its fraud provision. A self-spreading deployment that changes victims' software or settings may impair integrity even when it does not deny service. That matters because Rule 41's dispersed-computer branch specifically references §1030(a)(5). The KV affidavit relies on this integrity theory, rather than on fraud or an attack against government addresses.

Private civil relief is also narrower than a general government injunction but broader than fraud-only lawsuits. An injured provider or other person must establish a CFAA violation, damage or loss, and a qualifying factor. The common economic factor is at least $5,000 loss during a year; reasonable incident response and restoration costs are included in the loss definition. Other qualifying factors concern medical care, injury, public health/safety and specified government computers. Damage to ten computers is a criminal penalty factor but is excluded from the civil subsection's enumerated list.

The Act does not establish AI criminal personhood. Mens rea and attribution to a responsible legal person remain separate issues. Nor does an unwanted purpose automatically convert permitted access into unauthorized access: [[Van Buren v United States (2021)]] and [[DOJ CFAA charging policy - Justice Manual 9-48]] qualify that inference. Lawful compute purchase and consensual copying remain materially different from intrusion.

## Key numbers
- $5,000 aggregate loss in one year: §1030(c)(4)(A)(i)(I), relevant to civil relief (^f3).
- Two-year civil filing limit: §1030(g).
- Latest substantive amendment found: 2020 (^f4).

## Methods and limits
Read §§(a),(b),(c)(4),(e)–(j) and amendment history. Injury-specific civil suits and conviction-linked forfeiture do not automatically permit seizure of all third-party hardware. Currentness beyond accessible indexed September 2026 text is not independently established.
