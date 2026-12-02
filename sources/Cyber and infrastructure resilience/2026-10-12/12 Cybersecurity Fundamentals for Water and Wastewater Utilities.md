---
type: source
kind: report
title: "12 Cybersecurity Fundamentals for Water and Wastewater Utilities: Recommended Practices to Reduce Exploitable Weaknesses and Consequences of Attacks"
author: ["WaterISAC"]
issued: 2024-12
publisher: "WaterISAC"
link: "https://www.waterisac.org/wp-content/uploads/2024/12/WaterISAC_12-Fundamentals_FULL-12-High-Res.pdf"
accessed: 2026-10-12
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Near-miss and incident sharing among infrastructure operators","Water utility cyber assistance and remediation outcomes"]
found-by: "codex-1"
written-by: "gpt-6; full-text pass by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# 12 Cybersecurity Fundamentals for Water and Wastewater Utilities

**Provenance.** Original public WaterISAC guidance; cover says released December 2024. Root and parallel reader read Fundamental 12, especially printed pp.73–75, and cover. [Archive](https://www.waterisac.org/tlpclear-cybersecurity-fundamentals-water-and-wastewater-utilities-archive) documents staged 2024 release; [WaterISAC's compendium page](https://www.waterisac.org/tlpclear-waterisacs-cybersecurity-fundamentals-for-water-and-wastewater-utilities-small-systems-guidance-compendium) says consolidation under one cover occurred in May 2025. The URL's directory alone was not used to date it. On 2026-10-12 the full-text pass checked f1–f3, v1 and the key numbers against the 78-page PDF (printed page numbers); all match. The PDF itself carries no TLP or redistribution notice, and WaterISAC's archive page labels the set TLP:CLEAR and open to members and non-members, so it was reproduced in full (one published default password and some lock-bypass method details omitted). Full text: 12 Cybersecurity Fundamentals for Water and Wastewater Utilities - Full text.

**Who is behind it.** WaterISAC is the sector's private nonprofit sharing organization. Its guidance mixes practical security advice with advocacy for participation in its services. Director Jennifer Lyn Walker contributes a named insider assessment of reporting reluctance, not a quantified survey.

## Facts

- Intake explicitly includes "Successful ransomware attacks or close calls" and attempted phishing/social engineering (Fundamental 12, p.74). As of this edition; original published intake scope, not observed reporting coverage. ^f1
- WaterISAC first secures "express permission" then anonymizes a report before using it in its products (p.73). As of this edition; original institutional commitment. ^f2
- Consented data goes into a "protected database" and typically "TLP:AMBER" advisories, quarterly summaries and threat analysis (p.74). As of this edition; original workflow description, not an audit of confidentiality. ^f3

## Views

- Walker writes "Everyone wants to know; few are willing to share" (Director's Note, p.73), arguing that anonymous community reporting can improve awareness without public disclosure. Insider qualitative assessment; no reporting-rate estimate or confidence interval. ^v1

## Summary

It accepts suspicious activity, failed attempts and close calls alongside successful compromises. Analysts follow up with the submitting operator, seek permission to use information, remove identifying details and incorporate it into reports. Technical observables can support detection and blocking; longer products convey trends and lessons.

This architecture creates a distinction between information collection and recipient implementation. It describes how a lesson reaches utilities, but does not specify a universal requirement that every recipient assess applicability, assign an owner, implement a correction and report a validation result. Absence of such a requirement in the read section does not prove WaterISAC never follows up privately.

An intervention would need a clearly identified gap beyond existing confidential intake and distribution. One hypothesis is to add structured recipient follow-through for a small set of technically specific lessons, with appropriate vendor participation. That is an inference for research, not a recommendation endorsed or evaluated by this guide.

The director's concern about reluctance is also useful adoption evidence, but only qualitative. A pilot should measure who submits, what technical detail survives anonymization and who can act. Otherwise it could collect informative stories from mature operators while missing smaller systems with fewer resources. The source supplies no representative denominator or quantified remediation effect. Compare [[WaterISAC Cybersecurity Incident Report Summary - 2025 Q4]] for the limits of current incident statistics and [[WaterISAC Case Study 003 - Ransomware 2021]] for a concrete incident response that does not establish peer uptake.

## Key numbers

- Three intake routes: confidential web report, email, analyst telephone (p.73).
- Guidance has 12 fundamentals (Contents; Preface, p.1); this note reads the sharing chapter, not all technical recommendations.
- Reportable physical incidents include financial losses of "$10,000 or more (per instance.)" (p.74).
- No near-miss submission, recipient-fix or recurrence-rate denominator in the read chapter.

## Methods and limits

Provider guidance and institutional self-description. Public guide differs from confidential incident products it describes; it is not itself evidence of a TLP:AMBER incident's contents. Not an independent effectiveness evaluation, and not a current legal opinion about reporting obligations.
