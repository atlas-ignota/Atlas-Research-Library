---
type: "source"
kind: "report"
title: "A Guide to Understanding Covert Channel Analysis of Trusted Systems"
author: ["National Computer Security Center","Gligor, Virgil D."]
issued: "1993-11"
publisher: "National Computer Security Center"
link: "https://irp.fas.org/nsa/rainbow/tg030.htm"
report-number: "NCSC-TG-030, Version 1; Library No. S-240,572"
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

# A Guide to Understanding Covert Channel Analysis of Trusted Systems

**Provenance.** NCSC guide, found via the requested historical standards. Read the original text in FAS's transcription, especially §§1.2, 4, 5 and 7. Acknowledgments name Gligor as primary author and Millen as contributor to identification and bandwidth estimation. The HTML explicitly lacks some figures and equations.

**Who is behind it.** NSA's National Computer Security Center advising vendors, evaluators and accreditors. Its foreword and §1.2 distinguish recommendations from TCSEC compliance requirements. It is institutional guidance, not a product evaluation. Its historical statement that bandwidth policy can change prevents treating it as present policy.

## Facts

- Its own status is explicit: recommendations include matters "not required by the TCSEC" (§1.2). Original guidance, November 1993. ^f1
- The generic handling policy uses b = 0.1 bits/second and B = 1 bit/second, but says they "are not justified based on any specific policy" (§5.4). Section 7.1.3 places these numerical limits outside TCSEC's purview and says "System accreditors should specify these limits" for the threat environment. Original interpretation/recommendation, 1993. ^f2
- For 64-bit session keys lasting eight hours, a 0.1 bit/second channel discloses a key "in less than 11 minutes"; the guide instead suggests "a B of 0.002 bit/second" (§5.5, Example 19). Original illustrative threat analysis, 1993, not a threshold imposed on all products. The rate would take at least eight hours to disclose 64 bits. ^f3
- The contrasting satellite example has 512×512 pixels at 8 bits/pixel and up to 10,000 frames. At 10,000 bits/second it estimates about 200 seconds/frame and 18 frames/hour; it calls the resulting threat negligible in that hypothetical environment (§5.5, Example 19). Exact anchor: "b can be set to 10,000 bits/second or even higher." Original illustration, 1993; assumptions about information value and audit detection are judgments, not measured security outcomes. ^f4
- Capacity estimates should assume only the sender and receiver are present and select the fastest feasible primitives; the guide requires repeatability: "All primitive measurements and process-switching time measurements must be repeatable" (§§4.1.1–4.1.5). Include environment setup and context switches; avoid counting speedups unusable in the exploitation scenario. Original methodological guidance, 1993. ^f5
- It expressly discusses finite leakage: "Transient covert channels are those which transfer a fixed amount of data and then cease to exist" (§4.1.7). It warns that sufficiently large transient leakage still needs handling. Section 4.1.6 also discusses serial/parallel aggregation but says TCSEC neither requires nor recommends aggregation analysis. Original guidance, 1993. ^f6
- Secure Xenix's upgraded-directory example produces "0.512 bits/second" with the information-theoretic method (§4.2.1, Example 11), versus "0.572bits/sec" with the informal formula (§4.2.2, Example 12). Measurements of primitives on an IBM PS/2 Model 80 underlie the worked estimates; these are not measured end-to-end transmission rates or a product acceptance report. The displayed scalar results were read directly; missing graph/formula content was not reconstructed. ^f7

## Views

- NCSC argues that appropriate limits require application threat analysis, considering information value, channel exploitability, noise, auditing and aggregation (§5.5). The key-versus-images example explicitly gives small valuable disclosures different treatment from bulk data; it does not call this the later small-message criterion. No probability is assigned. ^v1
- NCSC favors Millen's information-theoretic approach over equal-frequency informal formulas when symbol durations differ; optimized coding can exploit asymmetry. A1's formal-method requirement suggests that approach or another information-theoretic method accepted case by case (§§4.2.3, 7.3). This is the guide's recommendation, not a claim that all evaluators used it. ^v2

## Summary

The guide separates four tasks: identifying channels, estimating maximum attainable bandwidth, choosing how to handle them and supplying assurance evidence. Its key contribution to threshold justification is not another universal rate: it explicitly rejects deriving suitable limits without the application environment. The hypothetical session-key example is directly about a small disclosure whose useful lifetime matters. Its image example tolerates a much larger bit rate under quite different judgments about fractional disclosure and audit detection.

For estimation, the guide models noiseless finite-state channels with timed transitions. Counts of distinguishable transmissions determine asymptotic capacity; choosing ordinary equally frequent binary symbols need not attain that maximum. Practical timing must include setup, successful versus unsuccessful calls, and context switching, under stated hardware, memory and cache configurations. Worst-case estimates remove unrelated workload interference rather than relying on ordinary system noise. Real transmission tests and repeatable primitive measurements have different evidentiary roles.

The guide also addresses transient channels and channel aggregation, while explaining that TCSEC's own obligations do not automatically cover every such analytical extension. Its generic handling policy allows residual channels and even channels over the nominal upper limit; the accreditors, rather than the standard's designers alone, must decide appropriate environment-specific numbers.

## Key numbers

b = 0.1 and B = 1 bits/second are generic suggested values (§5.4). The key example suggests B = 0.002 bit/second for 64 bits/eight hours; the image example allows b = 10,000 bits/second (§5.5). Secure Xenix worked capacities are 0.512 and 0.572 bits/second under different methods (§4.2).

## Methods and limits

Original standards interpretation and worked examples. No empirical validation of the key/image risk judgments. The HTML omits figures and a formula; retain those omissions in the full text. Read [[Millen - Finite-state noiseless covert channels]] for the original method and [[Covert Channels - Here to Stay - Small Message Criterion]] for finite-time fidelity.
