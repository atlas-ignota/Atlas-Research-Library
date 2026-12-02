---
type: "source"
kind: "report"
title: "Guidelines on the implementation of the transparency obligations for certain AI systems under Article 50 of Regulation (EU) 2024/1689 (the AI Act)"
author: ["European Commission"]
issued: "2026-07-20"
publisher: "European Commission"
link: "https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems"
report-number: "C(2026) 5054 final ANNEX"
accessed: "2026-10-18"
license: "CC BY 4.0 under the Commission website reuse notice"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Content provenance standards, deployment and limits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: unreviewed
standing: noncanonical
---

# Guidelines on the implementation of the transparency obligations for certain AI systems under Article 50 of Regulation (EU) 2024/1689 (the AI Act)

**Provenance.** Final guidelines PDF linked by the Commission's 20 July publication page, retrieved with fetch-source and checked against its title/cover. Read relevant paragraphs in Sections 1–2, 4, 6 and 8, especially 56–78, 113–116, 136–138 and 147–155. Printed page numbers are one less than PDF page numbers after the cover. The May consultation draft is an earlier version, not the edition used here.

**Who is behind it.** Commission implementation guidance informed by stakeholder consultation and Member States through the AI Board. The Commission administers part of the regime and favours a predictable compliance pathway; this is its interpretation rather than a court judgment or independent compliance study.

## Facts

- The document states "These Guidelines are non-binding" (para. 5, printed p. 3); authoritative interpretation ultimately belongs to the CJEU. As of 2026-07-20; original statement of the guidance's legal status. ^f1
- Both marking and detection must be supplied: "Fulfilling only one element" will not suffice (para. 70, p. 24). Paragraphs 71–78 separate machine-readable marking from availability of means to detect it and obtain human-readable results; they do not require keeping a complete provenance chain. Same as-of; Commission interpretation of [Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50), not a measurement of detector access. ^f2
- The guidelines exclude "Source code" intended to be interpreted/compiled/executed by a computing system, including integral comments, and other specified machine-only/intermediate outputs (para. 68, p. 23). Standard editing/minor alterations have separate exceptions (paras. 90–92, p. 28). Same as-of; interpretation delimiting covered output, not an all-generated-text rule. ^f3
- Deepfake assessment is contextual and "does not require the intention of the deployer to deceive or mislead" (para. 114, p. 34). Paragraphs 113–116 include realistic generated subjects and foreseeable audiences while excluding examples with no potential to mislead. Same as-of; Commission interpretation of the statutory definition. ^f4
- The editorial exception requires human review/editorial control and an accountable person; "Any substantive AI intervention occurring after the human review or editorial control process has taken place will therefore cause the exception to become void" (para. 136 continuation, p. 44). Same as-of; original guidance, with concrete counterexample of superficial checking after AI review. ^f5
- Paragraph 153 gives qualifying existing generative systems a transition "by 2 December 2026" for Article 50(2), while interactive-system disclosure still applies from 2 August (pp. 49–50). Same as-of; repeats the adopted Omnibus rule, independently checked in [[Digital Omnibus on AI 2026 - Enacted Article 50 transition]]. ^f6
- Retroactivity differs by output: pre-August deepfakes need no retroactive label, but texts generated earlier and "published on or after that date, they need to be labelled" (para. 154, p. 50). Same as-of; Commission's distinct generation/publication clocks, rather than a universal pre-August-content exemption. ^f7
- Supervisors can act "on their own initiative or following a complaint" (para. 151, p. 49). Paragraph 152 states a EUR 15 million/3% undertaking ceiling, with lower-of protection for SMEs; this is a potential sanction, not a fine imposed. Same as-of; guidance summarising law. ^f8

## Views

- The Commission recommends code adherence as a predictable route; for signatories supervisors will assess implementation of its measures. Non-signatories may use adequate alternatives, but should explain them, for example through a gap analysis, and may face more information/access requests (paras. 147–149, p. 48). This is an announced supervisory approach, not evidence of actual requests. ^v1

## Summary

The guidelines interpret all four Article 50 duties: disclosure of direct AI interaction, machine-readable marking and detection of synthetic content, notice of emotion recognition/biometric categorisation, and deployer disclosure of deepfakes or specified public-interest text. They make clear that multiple duties can apply to one workflow and different actors may hold different responsibilities. Open-source release does not exempt a system that falls within Article 50.

For marking, the central distinction is between attaching a signal and providing usable detection. A provider can use upstream or third-party technology but remains responsible for compliance. The guidance permits a single technique or a combination if the four statutory qualities are met, and does not mandate an entire provenance history or a specific named protocol. It excludes specified code, short symbolic outputs and machine-only/intermediate processing, and separately interprets the standard-editing exceptions. These scope limits should travel with any claim that every generated output must be watermarked.

For deployers, a realistic subject need not be an identifiable existing person to create a deepfake, but context and potential false appearance matter. Artistic works retain a tailored disclosure regime. The public-interest-text exception depends on meaningful human review or editorial control plus editorial responsibility; superficial checking or substantive AI changes after review can fail it.

The timing section expressly limits legacy-system grandfathering to provider marking/detection. It also distinguishes older deepfakes from older text published after the application date. Supervision is assigned to competent national authorities, the AI Office within its system jurisdiction, and EDPS for EU institutions. Code adherence changes how compliance is demonstrated; it does not itself establish compliance. The document provides interpretation and examples, not counts of marked outputs, observed viewer labels, completed inspections or infringement findings.

## Key numbers

- 2026-08-02: general Article 50 application; 2026-12-02: qualifying legacy-system Article 50(2) transition only (paras. 153–154, pp. 49–50; ^f6–^f7).
- EUR 15 million or 3%: stated undertaking fine ceiling, with qualifications for smaller enterprises (para. 152, p. 49; ^f8).

## Methods and limits

Non-binding legal interpretation and hypothetical examples. No measured compliance sample. Paragraph references are preferable to extraction order; the opening four-duty table was flattened in extraction and is not used for quantitative claims. Apply the enacted consolidated law alongside this guidance.
