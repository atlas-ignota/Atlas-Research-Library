---
type: "source"
kind: "paper"
title: "A holistic analysis of web-based public key infrastructure failures: comparing experts' perceptions and real-world incidents"
author: ["Hadan, Hilda","Serrano, Nicolas","Camp, L Jean"]
issued: "2021-01-01"
publisher: "Journal of Cybersecurity"
link: "https://doi.org/10.1093/cybsec/tyab025"
doi: "10.1093/cybsec/tyab025"
accessed: "2026-10-17"
license: "https://creativecommons.org/licenses/by-nc/4.0/"
tier: 1
areas: ["AI security and control"]
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# A holistic analysis of web-based public key infrastructure failures: comparing experts' perceptions and real-world incidents

**Provenance.** Journal article found through searches for empirical CA incident studies. DOI metadata verified with bib; its generic 2021-01-01 date differs from the publisher page's explicit publication date, 2021-12-20. Full article recovered from the [publisher CDN](https://oup.silverchair-cdn.com/article-minimal/6470936) after the canonical page failed. Earlier version of the same research: [A Complete Study of P.K.I. (PKI's Known Incidents), 2019](https://doi.org/10.2139/ssrn.3425554), DOI verified separately; do not treat its older sample as independent or mix denominators.

**Who is behind it.** Indiana University researchers in usable security and PKI. Funding includes NSF CNS1565375/CNS1814518, NSA, Cisco, Google, Comcast and IU's Ostrom Workshop; no conflicts declared. Google participates in the system studied as a browser/root-store and CT actor. This is academic analysis of public reports plus 18 separate expert interviews.

## Facts

- The authors retained "557 unique and unrepeated incidents; 474 came from this data source" after screening over 1,800 Bugzilla bugs (Data collection). The final sample spans 2001–January 2020 and supplements Bugzilla with other public sources. Original dataset construction. ^f1
- Table 1's total row reads "Total 352 205 557 36.80%", under third-party, self, total and self-reporting-rate columns respectively. Thus 352 third-party and 205 self disclosures in the sample. Original coded counts; HTML table cells/headers checked directly, as of the January 2020 endpoint. ^f2
- “Audit report failures” has 47 third-party, 17 self and 64 total in Table 1. Appendix 3 defines it as "Having errors, delay, or completely missing audit reports" (Table A2). This category is not a count of auditors missing later-discovered defects. Original coding/counts. ^f3
- The same audit row prints "39.41%", conflicting with its 17/64 counts; calculated 17÷64 is 26.56%. This inconsistency is present in the publisher HTML cells, not just PDF text flattening. Counts retained, source percentage quarantined. ^f4
- Discloser is coded as whether the responsible entity disclosed the incident (Quantitative data compilation). The authors explicitly note reporting year can differ from occurrence year. Exact field description: "Which party disclosed the incident". This measures disclosure attribution, not necessarily who first detected the flaw. ^f5

## Views

- Hadan, Serrano and Camp emphasize organizational practices, requirements misunderstanding and ordinary failures as important sources of PKI risk. They infer CT helps outside discovery and subsequent self-disclosure, but supply descriptive historical patterns rather than a causal treatment estimate (Evolution of self-reporting; Discussion/Conclusion). ^v1

## Summary

The study offers a substantial incident-level baseline, combining a deduplicated public incident collection with qualitative coding and a separate interview study. Its self-versus-third-party counts are useful precisely when kept within the 2001–January 2020 collection and its disclosure definition. They do not describe all certificates, all CAs, every unreported failure, or current reporting behavior. The Bugzilla backbone is supplemented by other public sources and a repeated-coding process; where several causes exist, coders select a dominant cause.

An especially important category distinction concerns audits. The study's audit-report failures are missing, delayed or erroneous assurance documents. They cannot answer how often an auditor issued a clean opinion before an outsider uncovered an operational defect. That would require matched audit vintages and later discoveries. The publisher table also has an internally inconsistent percentage in this row. The note preserves the labeled counts and the conflict rather than silently correcting or spreading the percentage.

## Key numbers

- 557 incidents, 2001–January 2020; 474 from Bugzilla (f1).
- 352 third-party / 205 self disclosures, 36.80% self (Table 1; f2).
- 64 audit-report failures: 47 third-party / 17 self; printed percentage inconsistent (f3–f4).

## Methods and limits

Iterative codebook, multi-researcher review and repeated independent coding; 18 expert interviews are a separate sample. Public-report selection, evolving detection/reporting, dominant-cause coding and no reliable common harm scale limit inference. Disclosure is not always discovery. No denominator for auditor miss rates, and no issuance-volume normalization.
