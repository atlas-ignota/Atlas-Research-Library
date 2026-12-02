---
type: "source"
kind: "report"
title: "Considerations for Developing Artificial Intelligence Systems in Nuclear Applications"
author: ["Canadian Nuclear Safety Commission","Office for Nuclear Regulation","United States Nuclear Regulatory Commission"]
issued: 2024
publisher: "CNSC; ONR; NRC"
link: "https://www.onr.org.uk/media/03zl1osf/canukus_trilateral_ai_principles_paper_2024_08_28-final.pdf"
accessed: "2026-10-15"
tier: 1
areas: ["AI security and control"]
topics: ["Engineering assurance cases for AI safety"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Considerations for Developing Artificial Intelligence Systems in Nuclear Applications

**Provenance.** September2024 trilateral regulator paper, found through nuclear AI/tool-assurance searches. Read disclaimer, national differences, use-case classification and engineering principles closely, plus lifecycle and documenting-assurance sections. Principal authors named in acknowledgments: Kevin Lee, Andrew White, Daniel Finnigan and Matt Dennis.

**Who is behind it.** Canadian, UK and US nuclear regulators. Joint anticipatory analysis benefits from regulatory expertise, but deliberately avoids creating a harmonized approval or superseding national frameworks.

## Facts

- The disclaimer says the document is neither "requirements or guidance" from the regulators (printed p.ii, PDFp.3). As of September2024; original authority limitation. ^f1
- For design/maintenance aids whose output can be verified before action, "a robust verification process is required for any outputs" (§3, printed p.4). As of September2024 principles; original regulatory thinking, not a new enforceable license requirement. ^f2
- Classification considers whether the tool can introduce a fault, "miss an existing fault", and have its outputs independently verified (§3, printed p.5). As of 2024; original framework. ^f3

## Views

- The regulators regard existing nuclear standards, including IEEE7-4.3.2 and IEC60880 tool provisions, as potential starting points, accompanied by gap analysis for AI (§§3–4). They favour simpler and independent protective systems where AI failures cannot be adequately characterized. No quantitative confidence estimate is supplied. ^v1
- The paper warns that one country's acceptance does not imply another's acceptance (§2), and that nuclear-specific AI standards do not yet sufficiently assure high-consequence applications (§9). These are 2024 judgments, not a finding that no subsequent acceptance has occurred. ^v2

## Summary

The paper explicitly separates AI aiding a safety-system designer from AI controlling equipment before output checks are possible. That distinction is more useful for AI-generated code and proofs than a simple rule about whether AI is present. An unrevealed error in an engineering aid can still have major consequences, so time for review does not itself establish that the review is robust. Common-cause exposure across plants is also relevant when the same tool supplies many developers.

The proposed reasoning starts with error propagation: can the tool insert a defect, hide one, or produce output that another process verifies? Conventional nuclear software principles remain relevant, but AI creates gaps in transparency, data management, maintenance and failure analysis. Licensees retain responsibility for the complete system. The paper is intentionally a principles discussion rather than operative regulator guidance; [[NRC RG 1.168 - Software verification and development tools]] provides an older concrete acceptable-compliance route for tools.

## Key numbers

- Four regions formed by AI autonomy and significance of failure (Figure1, p.3); these are qualitative categories, not quantified failure probabilities.
- Three participating regulators, with distinct national approval processes (§2).

## Methods and limits

Institutional expert principles, no approved generator, trial denominator or accepted AI-written proof. The source's discussion of limited experience is dated2024 and cannot establish a universal negative through2026.
