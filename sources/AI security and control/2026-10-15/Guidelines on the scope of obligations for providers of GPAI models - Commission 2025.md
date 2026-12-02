---
type: source
kind: report
title: "Commission Guidelines on the scope of the obligations for providers of general-purpose AI models established by Regulation (EU) 2024/1689 (AI Act)"
author: ["European Commission"]
issued: 2025-11-19
publisher: "European Commission"
link: "https://ec.europa.eu/newsroom/dae/redirection/document/118340"
report-number: "C(2025) 7719 final"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents", "EU AI incident-reporting duties and implementation", "Training compute declarations and estimation"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Commission Guidelines on the scope of the obligations for providers of general-purpose AI models (C(2025) 7719)

**Provenance.** A Commission Communication interpreting the AI Act's general-purpose AI (GPAI) obligations. The Commission's library page is https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act. A sub-agent ran `fetch-source` on the PDF linked there (document/118340); this lane read the text file's §1 and §5.2. Edition: the PDF reads "Brussels, 19.11.2025 C(2025) 7719 final". The reader reported the library page as dated 18 July 2025, when the guidelines were first presented; this lane did not check that page or any difference between the July text and this formal November Communication.

**Who is behind it.** The Commission (AI Office, DG CNECT), interpreting the law it enforces. The guidelines are not legally binding but, in the Commission's words on its providers page, "will guide enforcement". The regulator is describing itself.

## Facts

- The guidelines bring cybersecurity breaches into Article 55(1)(c): "The AI Office considers that this obligation covers serious cybersecurity breaches related to the model or its physical infrastructure, including the (self-)exfiltration of model parameters and cyberattacks" (§5.2, PDF pp. 25–26). As of November 2025; original interpretation. ^f1
- Definition: "the AI Office considers a 'serious incident' in the context of Chapter V AI Act as any incident or malfunctioning of a general-purpose AI model that directly or indirectly leads to any of the events listed in the corresponding definition for AI systems in Article 3(49), points (a) to (d), AI Act" (§5.2). Same date; original. ^f2
- Expected posture: "the AI Office expects proactive reporting by providers of general-purpose AI models with systemic risk, whether as part of commitments under a code of practice or as part of alternative means of demonstrating compliance". Such reporting "is without prejudice to the obligation to keep track of, document, and report relevant information about 'serious incidents' under Article 55(1), point (c)" (§5.2). The Office "will take a collaborative, staged, and proportionate approach" (§5.2). Same date; original. ^f3
- Follow-up powers listed include requesting measures "including implementing mitigation measures and recalling the model from the market (Article 93 AI Act)" and to "impose fines of up to 3% of global annual turnover or EUR 15 million, whichever is higher (Article 101 AI Act)" (§5.2). Same date; original summary of the statute. ^f4
- Confidentiality: "The Commission will ensure the confidentiality of the data obtained in the context of supervision, investigation, enforcement, and monitoring activities" (§5.2, citing Article 78). Same date; original. ^f5

## Views

- The Commission prefers informal cooperation first: "close informal cooperation with providers during the training" and engagement "through structured dialogues" at later stages of formal proceedings (§5.2). This is a stated enforcement philosophy, with no confidence given. ^v1

## Summary

The guidelines are the Commission's main interpretive text on what counts as a GPAI serious incident and how the AI Office will supervise. The Article 73 draft guidance for high-risk systems explicitly sets GPAI aside and points to these guidelines for the term ([[Draft Guidance Article 73 AI Act - Incident Reporting]]). The guidelines do two things for incident reporting. They import the Article 3(49)(a)–(d) harms (death or serious harm to health, critical-infrastructure disruption, fundamental-rights infringement, serious property or environmental harm) and read serious cybersecurity breaches, including weight self-exfiltration, into the duty. They also frame supervision as staged and collaborative: proactive reporting is expected, formal powers come later. The guidelines set no clocks. The day limits (two, five, ten, fifteen) and the four-week and sixty-day follow-ups come from the code of practice, Measure 9.3 ([[Code of Practice for General-Purpose AI Models - Safety and Security Chapter#^f2]]). The guidelines say nothing about whether harm caused during testing, before market placement, is in scope. That question is now disputed ([[EU's AI rules face first enforcement test over lab incidents - Euronews October 2026]]).

## Key numbers

- Fines up to 3% of global annual turnover or EUR 15 million, whichever is higher (^f4).
- Definition limbs: Article 3(49)(a)–(d) (^f2).

## Methods and limits

- Only §1 and §5.2 were read. The rest (GPAI definition, downstream modifiers, open-source exceptions, compute annex) was not.
- The July 2025 presentation and this November Communication were not compared.

## 2026-10-15 — codex-2 — gpt-6 (Codex): lifecycle and pre-market duties

**Provenance.** Read §§2.1–2.3 (relevant definition, lifecycle and notification passages), 3.1.2–3.1.3 and 5.2–5.3 in the existing full-text archive of C(2025) 7719. This extends the original reading limited to §§1/5.2. It narrows the earlier Summary's statement that the guidelines say nothing about testing before market placement: there is no escape-specific ruling, but there is directly relevant development/lifecycle interpretation.

### Facts

- The Commission treats a model's lifecycle as beginning “at the start of the large pre-training run”; stages of the provider's subsequent development before/after marketing remain the same model (§2.2, para. 22, printed p.7/PDF p.10). As of 19 November 2025; original administrative interpretation. ^c2scope-f1
- Under that reading, Article 55(1) systemic-risk assessment/mitigation “must be carried out continuously for each model throughout its entire lifecycle” (§2.2, para.23, printed p.8/PDF p.11). Same date; original interpretation. This passage does not separately enumerate incident reporting. ^c2scope-f2
- Notification may precede completed training; providers should estimate compute before starting the foundational run (§2.3.2, paras.29–30, printed pp.9–10/PDF pp.12–13). The guidelines say providers already planning systemic-risk models for later market placement were expected to notify after 2 August 2025 (§5.3, final paragraph, printed p.28/PDF p.31). Same date; original interpretation of Article 52. ^c2scope-f3
- Examples of model placement include internal processes essential to third-party products/services or affecting natural persons' Union rights (§3.1.2, para.51, printed p.15/PDF p.18). Integration of an own model into an own marketed/operational system also counts (§3.1.3, para.54, printed p.16/PDF p.19). Same date; original interpretation, requiring case-by-case assessment under para.52. ^c2scope-f4
- The guidelines are “not binding for providers”; authoritative interpretation is for the CJEU (§1, para.9, printed p.2/PDF p.5). Same date; original legal-status disclaimer. ^c2scope-f5

The formal lifecycle interpretation and [[General-Purpose AI Models in the AI Act - Questions and Answers - AI Office]] provide a pre-existing development-stage rationale for regulation, qualifying a categorical testing exclusion. Neither text explicitly decides whether Article 55(1)(c) applies to an accidental pre-market escape. The model definition's research carve-out, the role of intended market placement, and statutory supply/intended-purpose concepts still require reconciliation. Merely asserting EU market impact does not reproduce that reasoning. The July presentation and November formal edition were not compared in this pass; the latter is the edition read.

## 2026-10-19 — codex-1 — gpt-6 (Codex; exact serving variant not exposed): notification quantity, timing and uncertainty

**Provenance of addition.** Re-fetched formal C(2025) 7719 final, 19 November 2025, and read §2.3.2 and Annex A.1–A.2. Same work and edition; existing topics retained. These are Commission interpretive expectations, not observations that individual providers complied.

- Providers should estimate cumulative compute "before starting this run" (§2.3.2, para. 30, printed pp. 9–10). Where initially below the threshold, they should monitor actual and expected use through the lifecycle. As interpreted November 2025; original guidance. A notification estimate may precede completion and differ from final realized compute. ^c1decl-20261019-f1
- The notification should give estimated compute "with two significant figures" plus the estimation approach and approximations (para. 31, printed p. 10, physical PDF p. 13). Same edition; original guidance about a quantity submitted to the regulator, rather than a public model-card field. ^c1decl-20261019-f2
- Providers may select a method yielding an estimate "accurate within an overall error margin of 30% of the reported estimate" in their best judgment (Annex A.2, para. 120, printed p. 30, physical PDF p. 33). Assumptions, method and uncertainty should be documented. Same edition; original tolerance expectation, not measured compliance. ^c1decl-20261019-f3
- Cumulative compute includes parameter updates and private synthetic-data generation, "including discarded data" (Annex A.1, printed p. 29). Its example counts all 100 generated samples even if only 10 are selected. Exclusions include diagnostic evaluations, publicly accessible synthetic-data generation, human research lessons, parent-model training in distillation, auxiliary reward/value models and activation recomputation (pp. 29–30). Same edition; original accounting interpretation. An independent pretraining-only estimate needs matching scope before comparison. ^c1decl-20261019-f4

**Why this addition matters.** Defines the declared quantity and its prospective and uncertainty boundaries. No actual notified values or accuracy finding is supplied here.
