---
type: "source"
kind: "judgment"
title: "In re OpenAI, Inc., Copyright Infringement Litigation — Stipulated Protective Order"
author: ["Wang, Ona T.","United States District Court, Southern District of New York"]
issued: "2025-07-24"
publisher: "United States District Court, Southern District of New York"
link: "https://storage.courtlistener.com/recap/gov.uscourts.nysd.640396/gov.uscourts.nysd.640396.367.0.pdf"
report-number: "1:25-md-03143-SHS-OTW, ECF 367"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Confidential inspection of AI training data and code in litigation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In re OpenAI, Inc., Copyright Infringement Litigation — Stipulated Protective Order

**Provenance.** Thirty-eight-page entered MDL order from RECAP. Found through the September 3 order and docket references to the unified protective regime. The actual approval page says July 24; secondary pages calling it July 21 are not used for the issue date. OpenAI MDL - July 2025 protective order - Full text

**Who is behind it.** Magistrate Judge Ona T. Wang approves negotiated terms for the centralized OpenAI cases, including Authors Guild and The New York Times. The protocol is a judicial access regime, not a developer security certification.

## Facts

- The order replaces prior confidentiality/source-code stipulations except as expressly preserved: "this Order shall supersede all prior stipulations" (¶1, p.5). As of 2025-07-24. Original order. ^f1
- Code is reviewed on standalone computers that may interconnect with one another or necessary devices, but cannot join an external LAN, intranet or Internet: "may not be linked to any other network" (¶21(a), p.13). As of 2025-07-24. Original order. ^f2
- The paper-excerpt regime has a presumptive per-producing-party, per-Action total of 900 pages and no more than 50 consecutive pages; earlier requests before June 18, 2025 are exempt: "nine hundred (900) pages of Source Code Material per producing party" (¶21(l), pp.17–18). As of 2025-07-24. Original order. ^f3
- Electronic notes cannot reproduce code; the producing party exports them but cannot review their substance: "The producing party shall not review the substance of the notes at any time" (¶21(e), p.15). As of 2025-07-24. Original order. ^f4
- Source-code recipients include outside counsel, experts and supporting staff, plus specified court/procedural recipients; it is not an unrestricted grant to client executives: "experts of the recipient and their staff" (¶27, pp.26–27). As of 2025-07-24. Original order. ^f5
- Experts must be named with résumé, employers and four years of testimony; a detailed objection is due within three business days and the opponent bears the risk/need burden: "within three (3) business days of delivering the notice" (¶29(a)–(b), pp.27–28). As of 2025-07-24. Original order. ^f6
- At entry the order retained separate training-data protocols for authors and news plaintiffs: "the Training Data Inspection Protocols at The New York Times ECF 254 and ECF 476" (¶22(b)–(c), pp.19–20). As of 2025-07-24. Original order. ^f7

## Views

- The stipulated order limits protected discovery to prosecuting, defending or settling the litigation and prohibits business, commercial or competitive uses (¶2, p.5). Its expert-dispute process makes specific demonstrated harm, rather than a blanket developer veto, the basis for denying access (¶29). ^v1

## Summary

This is the consolidated protective instrument for the author and news cases against OpenAI and Microsoft. It separates Confidential, attorneys’ eyes only, outside counsel’s eyes only and source-code designations. Its source-code category allows named experts and their support staff to review code under prescribed controls. Paragraph 27 also permits particular court-related recipients and contains a limited procedure for designated in-house counsel’s review of derivative materials. A shorthand description of “outside counsel and experts only” misses those qualifications.

The technical boundary is standalone review, with limited interconnection among the supplied review machines and devices. Reviewers cannot bring recording hardware into the room. Separate nonnetworked note-taking equipment permits non-code notes, exported through the producing party without substantive review. Paper excerpts are allowed for reasonable litigation needs, presumptively capped at 900 pages per producing party per Action and 50 consecutive pages, with a good-faith route to enlargement. Excerpts cannot be sent over networks; storage and courier rules continue outside the review room.

The order does not itself compel every source file, training dataset or model weight. It controls material made available and preserves other objections. Its training-data section initially continued the earlier author and news protocols. The later [[OpenAI MDL - August 2025 training data inspection protocol]] supplies a common training-data protocol and must be read alongside it. No production inventory, model parameter weights or technical security test was inspected for this note.

## Key numbers

- 900 presumptive source-code pages per producing party per Action; maximum 50 consecutive pages; print requests preceding June 18, 2025 exempt (¶21(l)).
- Seven business days’ notice for initial code inspection and four for a noncontiguous later inspection (¶21(c), p.14).
- Three business days for expert objections; two for meet-and-confer; five for the objector to seek court relief (¶29).

## Methods and limits

Read operative source-code, recipient, expert and training-data sections and approval page. Paragraph 6 exceptions to automatic cross-production mean that common litigation does not automatically authorize copying all code or training data between Actions.

## 2026-10-19 importer check - codex-1 - gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/OpenAI Copyright Litigation - Ordered Source Code Inspection Controls.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Entered ECF 367, 38-page PDF; filed July 24, 2025.

**Who is behind it.** Primary judicial approval of stipulated terms requested by litigation parties; court order is authoritative for obligations, not implementation/effectiveness.

### Facts

- Code-review machines may interconnect with necessary supplied devices but cannot link to any other network. Exact excerpt: "may not be linked to any other network" (Paragraph 21(a), printed p.13). As of 2025-07-24. Original entered court order. ^c1imp-20261019-22-f1
- Return/destruction is due within 60 days of final disposition; paragraph continues with certification requirement. Exact excerpt: "Within sixty (60) days after the final disposition of an Action" (Paragraph 38, printed p.32). As of 2025-07-24. Original entered court order. ^c1imp-20261019-22-f2

### Reading limits

Checked entered PDF ¶21 and ¶37–38 plus approval p.36; also read Midpage original-order reproduction. Not implementation, breach history or latest docket review.

The reviewer computers may interconnect with necessary supplied devices; the order prohibits linkage to any other network. This qualifies a general claim that every review machine is wholly disconnected from every other device.
