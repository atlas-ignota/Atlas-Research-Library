---
type: "source"
kind: "standard"
title: "Department of Defense Trusted Computer System Evaluation Criteria"
author: ["United States Department of Defense"]
issued: "1985-12-26"
publisher: "Department of Defense"
link: "https://irp.fas.org/nsa/rainbow/std001.htm"
report-number: "DoD 5200.28-STD"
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

# Department of Defense Trusted Computer System Evaluation Criteria

**Provenance.** Original 1985 standard, read in the Federation of American Scientists' government-document transcription. Located through the commissioned question and NCSC-TG-030. Targeted reading: B2, B3, A1 analysis requirements and §8; the 1983 predecessor is a different edition.

**Who is behind it.** DoD/NCSC evaluation criteria for trusted systems. Normative evaluation requirements coexist with explicitly labelled guidance; the numerical bandwidth passages are in the latter. Historical guidance is not a current accreditation decision or empirical harm threshold.

## Facts

- B2 requires a search for storage channels and maximum-bandwidth determination, allowing "actual measurement or by engineering estimation" (§3.2.3.1.3). Original requirement, 1985. B3's corresponding text covers covert channels generally (§3.3.3.1.3), and A1 adds "Formal methods shall be used in the analysis" (§4.1.3.1.3). ^f1
- Section 8 labels more than 100 bits/second high: "one hundred (100) bits per second"; its explicit rationale is the approximate output rate of then-common terminals. Original guidance, 1985, not a measured product channel or a blanket requirement to eliminate every channel above that rate. ^f2
- The same section says channels with maximum bandwidth below 1 bit/second "are acceptable in most application environments" (§8). Original guidance, 1985; justified by the potential cost and legitimate-performance penalty of reduction, with acknowledged exceptions. ^f3
- The audit recommendation starts at more than 0.1 bit/second: "one (1) bit in ten (10) seconds" (§8). Original guidance, 1985; the wording qualifies provision of the audit capability with wherever possible. This is a separate threshold from both the 1 and 100 bits/second values. ^f4

## Views

- DoD frames channel restriction as a performance/security tradeoff, with auditing and administrative correction as ways to address residual compromise (§8). No probability or quantified harm model is supplied. No message-length, fidelity, or finite-message latency criterion appears in the passages read. ^v1

## Summary

The standard supplies the institutional starting point for bandwidth-based covert-channel evaluation. Its class requirements concern search, capacity determination, auditing and documentation. They allow engineering estimates as an alternative to direct measurement; A1 adds formal methods. The numerical values often attributed to the Orange Book appear separately in a guideline. They distinguish a high rate, a usually acceptable low rate, and a rate above which auditing should be possible.

The reasoning is operational and technological: comparison with terminal output, the cost of suppressing channels embedded in system design, and the ability of administrators to detect and correct significant compromise. These passages do not derive a universal risk tolerance from the value of information, attacker objectives, message size or a response deadline. Read the later [[NCSC-TG-030 - Covert channel analysis and threat-based bandwidth limits]] for an explicit critique and threat-dependent examples. The distinction between guidance and a product's actual accepted residual channels is essential when using this source.

## Key numbers

More than 100 bits/second: high; below 1 bit/second: acceptable in most environments; more than 0.1 bit/second: recommended audit capability (§8). None is a product measurement.

## Methods and limits

Normative text and guidance, not an experiment. Targeted sections read; no claim that certification guarantees an absence of channels. The FAS HTML lacks the printed book's full pagination, so section identifiers are authoritative here.
