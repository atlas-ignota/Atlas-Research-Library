---
type: "source"
kind: "report"
title: "Final Evaluation Report: Honeywell Information Systems Multics MR11.0"
author: ["National Computer Security Center"]
issued: "1986-06-01"
publisher: "National Computer Security Center"
link: "https://multicians.org/multics-fer.pdf"
report-number: "CSC-EPL-85/003; Library No. S227,783"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Covert-channel capacity and assurance limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Final Evaluation Report: Honeywell Information Systems Multics MR11.0

**Provenance.** Original government evaluation, recovered through the Multicians historical archive. Read front matter and covert-channel, limiter and test-documentation passages. Visually verified the table on printed p.82 (PDF leaf 92). The foreword says evaluation used the 15 August 1983 criteria, not the December 1985 edition.

**Who is behind it.** NCSC evaluation team, with government and contractor participants. Independent assessment of Honeywell evidence; the detailed May 1985 vendor channel analysis is labelled proprietary and was not read.

## Facts

- The evaluator reports 47 candidate channels: 37 storage, 4 timing, 6 not channels. The figures were "engineering estimates" (p.82). Original evaluation record, June 1986, reporting vendor analysis; not end-to-end measured data rates. ^f1
- The visually checked table labels the following categories (p.82). Its small/trivial labels describe rates, not message lengths. Exact category anchor: "trivial". Original evaluator-published classification/disposition, 1986. ^f2

| Category | Estimated bandwidth | Count | Disposition recorded |
| --- | --- | ---: | --- |
| large | >100 bits/second | 10 | Lowered by adding noise or closed |
| moderate | 10–100 bits/second | 8 | Audited or lowered |
| small | 1–10 bits/second | 5 | Audited or documented |
| trivial | <1 bit/second | 11 | Ignored |
| privileged | No rate printed | 2 | Documented |
| generic | No rate printed | 1 | Closed |

- The described limiter checks after "100 events"; a process exceeding 100 events/second is delayed until bandwidth falls below "10 bits per second" (pp.58–59). Thresholds are adjustable; the text claims an aggregate 100 bits/second limit for combinations of counted events. Original described implementation, 1986; no short-burst leakage measurement is supplied. ^f3
- The team's test-document review checked the accuracy of estimated bandwidths and whether reduction methods "were actually effective" (p.90, Test Documentation). Original evaluation statement, 1986; the public report does not publish a channel-by-channel measured-rate table. ^f4

## Views

- NCSC concludes the system meets B2 covert-channel-analysis requirements (p.82). This is an evaluation judgment under the identified configuration/criteria, not a universal assertion that the displayed rates are safe. ^v1

## Summary

This report supplies unusually concrete public evidence of how an evaluation categorized residual channels. The rate bands and dispositions differ from a simplistic eliminate-everything-over-one-bit rule. Some channels were audited or documented; the slowest were ignored. The table combines originally identified rates with handling actions rather than publishing a single final residual-capacity inventory.

The process limiter counts channel-related events across mechanisms. Its description separates a trigger rate, an inserted-delay target and adjustable settings. The public report does not quantify how much an initial burst can disclose before the counter check, nor does its assertion about aggregate limiting establish coverage of every hardware timing channel. Pages 58–59 separately discuss timing channels and reliance on noise/difficulty of exploitation.

The table's rates are engineering estimates. Later test-documentation review addresses their accuracy and the effectiveness of reduction methods, but does not reveal the measurement trials needed to independently recompute each rate. The underlying proprietary report remains an evidentiary gap. Thus this source records an evaluator-applied handling scheme and a limiter design, with limited public measurement detail.

## Key numbers

47 candidates, 37 storage, 4 timing, 6 non-channels; storage-category counts total 37 (p.82). Limiter trigger 100 events/second, delay target 10 bits/second (pp.58–59).

## Methods and limits

OCR errors remain in the archived full text. Table alignment was checked visually, and rates were kept separate from dispositions and testing conclusions. No quantitative finite-message acceptance criterion found in the passages read.
