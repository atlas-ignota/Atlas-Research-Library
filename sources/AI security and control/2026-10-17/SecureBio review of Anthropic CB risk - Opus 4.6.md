---
type: "source"
kind: "report"
title: "Review of Anthropic’s Chemical and Biological Risk Report: Claude Opus 4.6"
author: ["Liu, Andrew Bo","Marshall, Eleanor","Donoughe, Seth","Götting, Jasper","Mueller, Ben"]
issued: "2026-07-28"
publisher: "SecureBio"
link: "https://securebio.org/resources/anthropic_feb_2026_risk_review.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Embedded AI evaluations and evaluator stop powers"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Review of Anthropic’s Chemical and Biological Risk Report: Claude Opus 4.6

**Provenance.** SecureBio's outside review of unredacted CB sections in [[Risk Report - February 2026 (Anthropic)]]. Read original report and review methodology. July 28 date comes from its publisher announcement; contributors are listed in §7. No DOI shown.

**Who is behind it.** Specialist biosecurity assessors, independently authored. SecureBio says Anthropic did not fund this work. Anthropic supplied private evidence and retained publication veto/redaction rights but used neither (§3, p.4). This is a delayed review of biological safeguards, not a weight-security audit or prelaunch certification.

## Facts

- Anthropic supplied an unredacted report on March 31, followed by “110 pages” and over 70 follow-up answers (§§1,3, pp.1–3). ^f1
- SecureBio tested public Opus 4.6 in April and July; it “refused 94.2%” of 398 hazardous prompts (§4.1.2, p.5; Appendix §8.2). Original evaluator finding; maximum reasoning, ten epochs. “This testing did not include jailbreaks.” (§3, p.4). ^f2
- Remediation delays were mainly “bandwidth- or infrastructure-related” (§4.2.4, p.7). As of review; external reviewers reporting on Anthropic's supplied information, not independently measuring every patch interval. ^f3
- For monitoring classifier-exempt users, reviewers “did not have access to quantitative data” (§4.3.2, p.8). As of July; original access/assurance limitation. ^f4
- Anthropic “exercised neither right” to veto or redact this review (§3, p.4). Original evaluator report; publication discretion still existed contractually. ^f5

## Views

- SecureBio broadly agrees that non-novel weapons risk is very low but not negligible and novel-weapons risk is low with substantial uncertainty. It judges expert-jailbreaker risk understated, recommends improved exempt-user monitoring and updating classifier constitutions, and excludes Fable/Mythos/Opus 5 from its conclusion (§§1,4–5). ^v1

## Summary

This is substantive outside scrutiny of the safeguards associated with ASL-3, published months after Opus 4.6's release. Reviewers saw the unredacted risk argument, classifier constitution, evaluation materials and answers to follow-up questions. They also ran their own hazardous-prompt test against public safeguards. Results support substantial refusal coverage on unmodified prompts while leaving jailbreak robustness as a separate issue.

The review identifies weaknesses within the developer's otherwise favorable risk assessment. Highly skilled attackers can make rapid progress against classifiers; remediation need not be quick; and the monitoring relied upon for users allowed past the classifier lacked quantitative effectiveness evidence available to reviewers. SecureBio's agreement is therefore qualified and model-specific. It says later Opus 4 variants have similar safeguards but deliberately does not extend the conclusion to subsequent, substantially different model families. Its account that ZDR was already removed for Fable/Mythos 5 is a reported change, not proof of full effectiveness of the replacement controls.

## Key numbers

- 94.2% refusal, 398 prompts, ten epochs: f2. Value is confirmed in prose, not inferred from table alignment.
- 110 pages and over 70 follow-ups: f1; these measure review access, not outcome assurance.

## Methods and limits

Private-document review and independent nonadversarial prompt testing. No end-to-end attack trial or model-weight security assessment. Review after launch; findings bounded by supplied data and retained publication rights.

## 2026-10-17 — codex-2 — gpt-6 (Codex): post-disclosure response check

**Provenance.** Reread original PDF §§1,3,4.2–4.5,5 and appendix follow-ups; checked its publisher announcement, main blog/resources index, Substack archive and later October statement. Same work: [July 28 announcement](https://securebio.org/blog/review-of-anthropics-unredacted-chemical/) and [Substack crosspost](https://securebio.substack.com/p/review-of-anthropics-unredacted-chemical).

### Views and scope

- SecureBio's July conclusion explicitly depends on safeguards: “this would change if the safeguards were to decline in effectiveness” (§4.4.2, printed p.9). This is the original conditional judgment, not a response to the August disclosure. Its monitoring discussion addresses approved exempt organizations, not a demonstrated audit of all vendor traffic (§4.3). ^v-c2-20261017-conditional

### Later record

[[SecureBio response on Anthropic evaluator terms - October 2026]] documents an October 16 statement that an August-report review remains ongoing. It does not discuss the vendor incident or expressly reaffirm, qualify or withdraw July's conclusion. [[SecureBio principles and practices for model assessment]] records its explicit errata commitment. An unchanged original document and a pending review cannot establish that the reviewer considered the new evidence and stood by its conclusion. No gap-specific public verdict was located in the stated search as of October 17; private or unindexed responses remain unknown.
