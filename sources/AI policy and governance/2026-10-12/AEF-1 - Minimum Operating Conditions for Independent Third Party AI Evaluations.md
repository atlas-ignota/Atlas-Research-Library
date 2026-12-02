---
type: source
kind: standard
title: "AEF-1: Minimum Operating Conditions for Independent Third Party AI Evaluations"
author: ["Stosz, Conrad", "Elmgren, Karson", "Foster, Charles", "Balston, George", "Donoughe, Seth", "Nedungadi, Samira", "Chen, Michael", "Götting, Jasper", "Paskov, Patricia", "Kapoor, Sayash", "Schwettmann, Sarah", "Bommasani, Rishi", "Righetti, Luca", "McGregor, Sean", "Werner, Grace", "Reich, Rob", "Narayanan, Arvind", "Barnes, Elizabeth", "Painter, Christopher", "Brundage, Miles", "Homewood, Aidan", "Siddharth, Divya", "Lalani, Faisal", "Teague, Charles", "Sevilla, Jaime", "Steinhardt, Jacob", "AI Evaluator Forum"]
issued: 2025-12-04
publisher: "AI Evaluator Forum"
link: "https://aievaluatorforum.org/AEF_1_Minimum_Operating_Conditions_for_Independent_Third_Party_AI_Evaluations.pdf"
accessed: 2026-10-12
tier: 1
areas: ["AI policy and governance", "AI security and control", "The field"]
topics: ["AI assurance professions and certification","AI auditor incentives and market levers","Third-party evaluation and audit of frontier AI"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AEF-1: Minimum Operating Conditions for Independent Third Party AI Evaluations

**Provenance.** A voluntary standard and checklist published by the AI Evaluator Forum as a 19-page PDF (12 pages of main text, references, the Appendix A checklist and Appendix B definitions). The PDF and the Forum's standard page both say "Version 1, updated December 4, 2025"; no earlier release date is shown, so `issued` uses that date. Landing page: https://aievaluatorforum.org/initiatives/minimum-operating-conditions. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF, the standard page and the Forum home page, and checked every quote. The checklist templates (.docx) and the evaluations that cite AEF-1 were not opened. The Forum site footer reads "© 2026 AI Evaluator Forum. All rights reserved."; the PDF itself carries no notice restricting redistribution. Full text: AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations - Full text.

**Who is behind it.**
- 26 authors from 13 organisations: Transluce, METR, the AI Verification and Evaluation Research Institute (AVERI), SecureBio, the Oxford Martin AI Governance Initiative, Princeton, MIT, Stanford, GovAI, the Collective Intelligence Project, Meridian Labs, Epoch AI and UC Berkeley. Conrad Stosz (Transluce) is the corresponding author.
- Several authors work at third-party evaluators (Transluce, METR, SecureBio, AVERI, Epoch AI) whose work this standard would certify. It is the evaluation industry writing its own professional norms. That gives real practitioner knowledge, and also an interest in standards that legitimise evaluators and secure access to developers.
- No funding statement appears in the PDF. The Forum describes itself as "a network of organizations conducting independent, third-party evaluations of AI systems" and says it "is not a legal entity in its own right and relies on voluntary participation from its members" (home page). No body enforces compliance.

## Facts

- Scope excludes method validity: "The standard does not cover all aspects of third-party AI evaluation. In particular, it does not address the many critical methodological considerations for conducting scientifically valid AI evaluations" (§2, p. 2). As of version 1, December 2025; original. ^f1
- Compliance is self-documented: evaluators fill out the Appendix A checklist and publish it with their results. "For any requirement in the checklist that cannot be fulfilled literally, justification should be provided for how the system provider and evaluator were able to achieve the same principle via alternative means" (§3, p. 3). Original. ^f2
- Structure: five principles (sufficient access and resources; minimized conflicts of interest; analytic autonomy; transparent methods and results; protection of sensitive information) and 26 conditions. 15 are marked "Requirement" and 11 "Recommendation" (§4 and Appendix A checklist; count by the importer). ^f3
- Minimum access is black-box: "At a minimum, evaluators must have open-ended black-box access" (§4, condition 1.1, p. 4). The checklist adds that "only 1.1.1 is required". Scaffolding, safeguard exemptions, intermediate states, fine-tuning, weights, other tools and user data depend on the evaluation (Appendix A). Original. ^f4
- Time: "at least 20 business days are often necessary to carry out the various stages of evaluations when assessing substantially novel systems or system characteristics" (condition 1.4, p. 5). Footnote 6 says this aligns with the EU Code of Practice Safety & Security Chapter, Appendix 3.4, and that METR's GPT-5 evaluation "took three weeks". See [[Code of Practice for General-Purpose AI Models - Safety and Security Chapter]]. ^f5
- Conflicts of interest: the evaluator "did not receive compensation contingent on the results" (condition 2.1, Requirement, p. 6). The provider may not own voting shares or board seats (2.2). Payment by the provider or its competitors, and funding from them, must be disclosed, not avoided (2.4). Staff "must recuse themselves if they hold direct equity in an evaluated system provider", but this excludes "indirect holdings ... such as through an index or mutual fund" (2.5, p. 7). Original. ^f6
- Editorial control is a requirement: "The evaluator retained editorial control over how they present the results of their evaluation" (condition 3.4, p. 8). Upfront disclosure rights (4.2), no narrowing of audiences (4.3), no misrepresentation (4.4) and timely disclosure (4.5) are only recommendations (pp. 9–10). The provider must not hold "authority to redact results to conceal concerning findings" (4.6, Requirement, p. 10). ^f7
- Provider permission is a requirement for non-public systems: the evaluator had "the system provider’s permission prior to releasing any" results based on non-public information or systems (condition 5.1, p. 11). ^f8
- Vulnerability disclosure: "evaluators should generally not withhold information about vulnerabilities in publicly available systems for longer than 60 days after disclosure to the system provider" (condition 5.4, p. 12). ^f9
- Uptake, as claimed by the Forum's own standard page (accessed 2026-10-12): it lists AEF-1 checklists in METR's "Frontier Risk Report" (May 2026), a Transluce mental-health evaluation (August 2026) and a SecureBio pre-release biosecurity assessment of "OpenAI's GPT-6 Astra" (September 2026). It also states "The EU AI Office has endorsed key provisions of the AEF-1 standard as a means for providers to comply with the independence provisions of the General-Purpose AI Code of Practice." Self-reported; not checked against an EU AI Office source. ^f10

## Views

- **Stosz et al.: independence needs third parties.** Independent evaluators "avoid the inherent conflicts of interests posed when AI providers evaluate themselves", and "Done right, independent evaluations can provide a much higher degree of trust in results" (§1). This is stated as a premise, with citations, not tested. ^v1
- **The authors: validation is weaker than audit.** Third parties that only validate a provider's own methods give "a lower standard of independence than that covered in this document" (§2). The standard targets evaluations used for public-safety assurance, regulatory mandates, release decisions and high-risk procurement (§2). ^v2
- **The authors: access limits what evaluators can find.** "methods to directly interpret a model’s internal activations are improving over time, but third-party evaluators are generally constrained in practice from using these methods on closed-weight models" (§1). Hence the menu of deeper access in condition 1.1, though only black-box access is required. ^v3
- **The Forum: adoption depends on developers.** "The success of AEF-1 requires adoption by a range of stakeholders, including frontier developers" (standard page). ^v4

## Summary

AEF-1 is the first published, evaluator-written standard for the operating conditions of independent third-party AI evaluations. It does not say how to run a valid evaluation. It says what an evaluator must be able to show about how it worked: what access it had, what its conflicts of interest were, how much methodological and editorial freedom it kept, how transparent its methods and results were, and how it protected sensitive information. Evaluators show compliance by publishing a filled-in checklist and explaining any departures.

The requirements are strongest on money and control. Pay may not depend on results, the provider may not control the evaluator, and conflict-of-interest policies, disclosures and recusals are mandatory. On publication the standard is weaker. Disclosure rights, no narrowing of audiences, no misrepresentation and timely disclosure are only recommendations. Releasing results on non-public systems requires the provider's permission. Redaction to hide concerning findings is barred, but a provider that refuses permission to publish on an unreleased system stays within the standard. Access is similar: only black-box query access is required, and deeper access is an "it depends" list.

The Forum's site reports early use by METR, Transluce and SecureBio, and says the EU AI Office has endorsed key provisions for Code of Practice compliance. The library has not verified either claim. [[Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies]], led by AVERI with many of the same authors, builds on AEF-1. It cites AEF-1 for the rule that payment should not depend on results, and for the conflict-of-interest disclosures, including financial dependence, that AEF-1 requires.

AEF-1 is the clearest current statement of what "independent" means to the evaluators themselves. It is also a baseline against which to check claims that a lab's model was "externally evaluated".

## Key numbers

- 26 authors from 13 organisations (title page).
- 5 principles; 26 conditions, of which 15 are requirements and 11 recommendations (§4; Appendix A; count by the importer).
- At least 20 business days often needed for novel systems (condition 1.4, p. 5).
- 60-day maximum withholding of vulnerabilities in public systems after notice to the provider (condition 5.4, p. 12).
- Version 1, updated 4 December 2025 (p. 3; standard page).

## Methods and limits

- Self-attestation. The evaluator fills in its own checklist. There is no auditor of the checklist, no sanction for false claims, and the Forum is not a legal entity.
- Disclosure, not prohibition. Provider payment, provider funding and staff ties to providers are allowed if disclosed (2.4). Only contingent pay, provider control and direct equity in the provider by evaluation staff are barred.
- Publication protections are mostly recommendations, and provider permission is required before releasing results on non-public systems (5.1). An evaluation can comply while being shown only to the provider.
- The access floor is black-box query access. The authors' own note on internals (v3) implies that compliant evaluations may miss what only deeper access would show.
- Method validity is out of scope (f1). Compliance says nothing about whether the evaluation measured the right thing.
- No evidence is offered that these conditions change evaluation outcomes. The conditions draw by analogy on credit-rating, PCAOB and EU Code of Practice rules (footnotes 7–10).
