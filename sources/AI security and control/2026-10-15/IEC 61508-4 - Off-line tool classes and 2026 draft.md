---
type: "source"
kind: "standard"
title: "IEC 61508-4:2010 — Functional Safety of Electrical/Electronic/Programmable Electronic Safety-Related Systems — Part 4: Definitions and Abbreviations"
author: ["International Electrotechnical Commission"]
issued: 2010
publisher: "IEC"
link: "https://webstore.iec.ch/en/publication/5518"
report-number: "IEC 61508-4:2010, edition 2"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# IEC 61508-4:2010 — Functional Safety of Electrical/Electronic/Programmable Electronic Safety-Related Systems — Part 4: Definitions and Abbreviations

**Provenance.** Read §3.2.11, printed p.13, in [SIST's original preview](https://preview.sist.si/sist-preview/14798/71c3e73affad46d29d424c00916f7bf8/IEC-61508-4-2010.pdf), text receipt downloads/8069d07afa5a20d4.txt. Catalogue checked against the2026 successor. The preview reserves reproduction rights; no full text made.

**Who is behind it.** IEC TC65/SC65A and national standards publisher SIST. Primary definitions, not regulatory authorization of an AI tool. The preview is incomplete and contains interleaved watermarks.

## Other versions

[IEC61508-4:2026 PRV](https://webstore.iec.ch/en/publication/117299), October2,2026, is an edition3 FDIS pre-release with voting through November13. Its abstract announces TIC1/TIC2/TIC3, tool-error detection TD, and AI-related software technology classes SWTC I/II/III. Only that abstract was read; no exact equivalence to the2010 classes is assumed.

## Facts

- T1 produces no outputs contributing to safety-system executable code/data: "generates no outputs" (§3.2.11, p.13). As of2010 edition; original definition. ^f1
- T2 supports test/verification and "can fail to reveal defects", but cannot directly create errors in executable software (§3.2.11, p.13). As of2010; original definition. ^f2
- T3 produces outputs that "directly or indirectly contribute" to executable code (§3.2.11, p.13). As of2010; original definition. ^f3

## Views

No AI-specific classification judgment is made in the2010 text. Applying these definitions to a generator or proof assistant is an analyst inference based on its actual use.

## Summary

The familiar T1/T2/T3 terminology distinguishes how a tool failure can reach software, not whether the tool is labelled AI. A generator feeding implementation is normally relevant to T3; a verifier that could conceal faults is relevant to T2. The complete workflow, including output checks, remains essential. These definitions do not by themselves specify the evidence required under Part3, and they should not be conflated with aviation's differently numbered qualification criteria or TQLs.

## Key numbers

- Three2010 off-line tool classes (§3.2.11); these are categorical failure-impact distinctions, not failure probabilities.

## Methods and limits

Only the2010 vocabulary clause and official2026 change abstract were read. Part3 §7.4.4 and the2026 normative qualification clauses remain uninspected. Preview notice: reproduction is restricted "without permission in writing". The complete standard is consequently not copied.
