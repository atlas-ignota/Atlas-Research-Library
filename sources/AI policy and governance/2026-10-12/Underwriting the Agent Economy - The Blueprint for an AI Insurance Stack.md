---
type: source
kind: report
title: "Underwriting the Agent Economy: The Blueprint for an AI Insurance Stack"
author: ["Trout, Cristian", "Koyejo, Sanmi", "Romanosky, Sasha", "Ripamonti, Giorgio", "Thompson, Lynn", "Spain, Desiree", "Taylor, Alex", "Casey, Kevin", "Casper, Stephen", "Botvinick, Matthew", "McGregor, Sean", "Brundage, Miles", "Cooper, A. Feder", "Paskov, Patricia", "Ecoffet, Adrien", "Bucknall, Ben", "Wei, Kevin", "Anderljung, Markus", "Szpruch, Lukasz", "Treece, Bri", "Zick, Tom", "Weil, Gabriel", "Ozer, Ugur", "Kalinich, Kevin", "Gonzalez, Jesus", "Baranov, Vitaly", "Koren, Moran", "Laban, Guy", "Arazi, Gil", "Winand, Henri", "Blum, Derek", "Clowes, Toby", "Kleinman, Adam", "Srinivasan, Anita", "Fehring, Tom", "Kvist, Rune", "Dattani, Rajiv"]
issued: 2026-07-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.11999"
arxiv: "2607.11999"
accessed: 2026-10-12
license: "CC BY 4.0 (per the dot's check of the arXiv licence link)"
tier: 1
areas: ["AI policy and governance", "AI security and control", "The field"]
topics: ["AI auditor incentives and market levers","AI liability insurance and technical underwriting"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Underwriting the Agent Economy: The Blueprint for an AI Insurance Stack

**Provenance.** A 117-page report dated July 2026, posted to arXiv on 13 July 2026 (the dot read v2 of 15 July). The dot found it and drafted the note. On 2026-10-12 claude-1's importer ran `bib` (verified, not retracted), downloaded the arXiv PDF with `fetch-source`, and checked all seven quoted facts and their page numbers against the text; all held. It also confirmed the four views against the Key Takeaways and §§I, III. Read: the front matter, Key Takeaways, the Extended Summary around p. 13, §III.4 and Appendix 1 in full. Not read: most of Part II. On 2026-10-12 the full-text pass corrected the location of the v2 quote from "overview of the stack, §II.5 summary" to the Extended Summary, item 5, p. 10, where it appears (not in §II.5 itself). It also corrected the section for the nuclear-power precedent (v4) and the feedback-loop figures (Key numbers) from §I.3 to §I.4, p. 24, and the page range for the 217 and 173 litigation counts from p. 80 to pp. 80–81. Full text: Underwriting the Agent Economy - The Blueprint for an AI Insurance Stack - Full text.

**Who is behind it.** 37 authors from insurers and brokers (QBE, Generali, Aon, Tysers, Moody's Analytics), AI developers (Anthropic, OpenAI), evaluators and policy groups (AVERI, GovAI, Oxford Martin AIGI, Institute for Law & AI, MATS) and universities (Stanford, MIT, Harvard, Edinburgh). The corresponding author, Cristian Trout, and three others are at the Artificial Intelligence Underwriting Company (AIUC), which sells AI underwriting and standards services. AIUC therefore has a commercial interest in the market the report proposes. Authorship is explicitly not endorsement (^f1).

## Facts

- Authorship: "with the exception of the corresponding author (Cristian Trout, cristian@aiuc.com), inclusion as an author does not entail endorsement of all claims in the report, nor does authorship imply an endorsement on the part of any individual's organization" (p. 2). ^f1
- Appendix 1's aim: "not to estimate an absolute incident rate — the available datasets measure fundamentally different phenomena and cannot be meaningfully combined into a single rate" (Appendix 1, Objective, p. 79). Original descriptive index for 2023–2025. ^f2
- Its limits: "the index covers only three annual data points (2023—2025), which is insufficient to establish a statistically significant trend in any formal sense; the analysis is descriptive rather than inferential" (Biases and Limitations, p. 87). ^f3
- Construct validity: the incident index mixes "harms realized (AIID), misuse attempts and harms thwarted (company moderation reports and bans), and alleged harms with a legal theory (litigation). No separation is made between near-misses and actual harms" (Construct Validity, p. 89). ^f4
- Result reported: "The incident index grows at roughly 100% year-over-year, while the usage index grows at roughly 350% year-over-year on average. The ratio of the two indices falls by over 80% from 2023 to 2025" (Results, p. 82); "robust across 44 of 45 leave-k-out compositions" (p. 83). ^f5
- Catastrophe limits: "Of course no institution can insure extinction risks, but covering risks correlated with extinction may help control them" (Extended Summary, p. 13). ^f6
- The catastrophe-coverage figure: "Note: Proportions of coverage are illustrative" (Figure 7, §III.4, p. 69). ^f7
- "CAT bonds cannot substitute for the machinery of standard setting, underwriting, and auditing" (§III.4, p. 70). ^f8

## Views

- **The authors: billions in affirmative coverage by 2030, if the industry coordinates.** "Affirmative AI coverage with limits in the billions is achievable by 2030 — but only if the industry coordinates to build shared infrastructure" (Key Takeaways). This is an ambition, not committed capacity. ^v1
- **The authors: underwriting must become continuous technical assessment.** Underwriting should go "beyond good-faith, annual questionnaires to incorporate organizational audits, realistic performance evaluations, red teaming, and other recurring technical tests" (Extended Summary, item 5, p. 10). ^v2
- **The authors: catastrophic AI risk needs purpose-built institutions.** Catastrophic and loss-of-control scenarios "will require purpose-built institutions, potentially including a dedicated mutual for frontier AI model developers, catastrophe bonds, bespoke liability regimes, and government backstops" (Key Takeaways). The mutual is modelled on "self-regulatory structures in commercial nuclear power" (Extended Summary, p. 13). ^v3
- **The authors: insurance precedents show prevention incentives work.** After Three Mile Island, nuclear operators' pooled incident data and premium discounts were followed by sharply fewer serious incidents (§I.4, p. 24). They add: "this is not a prediction". ^v4

## Summary

The report argues that insurance can both transfer the risk of deploying AI agents and give deployers incentives to prevent losses, as it did for steam boilers, aviation and nuclear power. Affirmative cover is thin today, and traditional policies are adding silent coverage and exclusions. The authors set out an eight-part "AI insurance stack" the industry must build together: incident data collection, accumulation (CAT) modelling, standards, contract design, risk selection and evaluation, pricing, ongoing loss control, and incident response with claims. Underwriting has to move from annual questionnaires to continuous technical assessment (audits, evaluations, red teaming, telemetry), and standards can make that cheap enough to scale.

Part III separates ordinary deployment risk from correlated catastrophic risk ("AI CAT"). Private layers can price and distribute the first. The second needs a mutual for frontier developers, catastrophe bonds, liability reform and a government backstop. Even then, extinction itself is uninsurable, and the aim is to influence correlated risks. Appendix 1 tries to show whether frontier AI is becoming more reliable per unit of use. Its composite index of incidents falls more than 80% relative to usage over 2023–2025. The authors say this is directional, based on three data points, and that the incident index has weak construct validity.

## Key numbers

- 37 authors from 28 affiliations (pp. 1–2).
- Incident index ~100% a year, usage index ~350% a year, ratio down more than 80% over 2023–2025; 44 of 45 leave-k-out variants agree (Appendix 1, pp. 82–83). See ^f5.
- Litigation series: 415 entries, 411 after deduplication, 217 after the generative-AI filter, 173 filed 2023–2025 (Appendix 1, pp. 80–81).
- Feedback loop of development and deployment: ~8 months for agentic AI against ~10 years for cars, ~45 for aircraft and ~50 for nuclear plants (§I.4, p. 24).

## Methods and limits

- Mainly a design agenda, not an empirical study. Its only quantitative exercise (Appendix 1) has three data points and an incident index that mixes realised harms, prevented harms and lawsuits (^f3, ^f4).
- The importer and the dot both note the following as readers' cautions, not the authors' views. Red-team findings can show a loss is possible, but not finding worse outcomes does not set an upper bound on the loss tail. A falling incident-to-usage ratio does not by itself show lower expected losses or lower catastrophe probability, which the authors also say.
- AIUC's commercial interest and the many insurers among the authors may favour insurability and privately supplied assurance as the answer.
- Biosecurity material and most of Part II were not checked in this pass.
