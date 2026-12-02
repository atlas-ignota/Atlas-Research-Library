---
type: source
kind: report
title: "Frontier Artificial Intelligence Framework"
author: ["xAI LLC"]
issued: 2026-06-30
publisher: "xAI"
link: "https://media.x.ai/v1/website/xai-frontier-artificial-intelligence-framework-30-june-2026-99c40684.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI security and control"]
topics: ["Frontier developer decision powers and external constraints"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Frontier Artificial Intelligence Framework

**Provenance.** Entire current nine-page framework read by delegated reader; root opened the official PDF linked from xAI's live safety page. Earlier [December 30, 2025 edition](https://data.x.ai/2025-12-31-xai-frontier-artificial-intelligence-framework.pdf) was compared. Current PDF browser metadata says "Privileged/Confidential DRAFT working FRAMEWORK DOC" while visible text presents a public effective framework. No full-text reproduction made because this conflicting confidentiality marker needs clarification.

**Who is behind it.** Developer-authored xAI policy. Its assurances are company claims, with commercial and reputational interests. The public hosting does not resolve the metadata conflict.

## Facts

- Governance relies on internal arrangements and "ongoing legal and compliance reviews"; the current section names no individual CEO, board or independent deciding body (§4, p.9). As of June 30, 2026; original policy. ^f1
- Security assurance references "SOC 2 Type II evaluations" (§2.4, pp.7–8). Same date; original company assertion, not proof of an independent catastrophic-risk audit. ^f2
- Response measures include revoking access or temporary shutdown and legally required incident reporting (§3, pp.8–9). Exact measure: "revoking access". Same date; original policy, with restoration approver unstated. ^f3
- The December predecessor assigned periodic audits to risk owners and included explicit whistleblower language (§4, p.9); those passages are absent in the June text. Same-work version comparison, 2025–2026. This documents changed public wording, not elimination of applicable legal protections. ^f4

## Views

- xAI frames proportionate risk assessment, mitigations and legal compliance as the basis for release and response decisions. No measured confidence in governance independence is supplied. ^v1

## Summary

The current xAI framework provides a risk-management and incident-response outline but little public detail about the allocation of ultimate authority. Its governance section refers to internal structures and continuing legal/compliance review. It does not identify a CEO, named safety officer, board committee or independent body with final amendment or risk-acceptance power. It would therefore be misleading to assign those powers to a named person from this text alone.

The document describes security controls and assurance through SOC 2 evaluations. That is relevant to organizational control practice, but should not be equated with a comprehensive independent review of catastrophic model risk, model coverage or senior override powers. The scope and evidence of a particular engagement would need to be inspected.

Its incident-response provisions include account-access revocation and temporary shutdown. These are operational remedies. The framework does not publish the counterpart procedure for restoring access, whether a second party must concur or whether resumption is reported to a board or outside reviewer.

Version comparison is informative. The December 2025 framework allocated periodic-audit responsibility to risk owners and included explicit whistleblower language. Those passages are no longer present in June's short governance section. This is a documented narrowing of public specification, not evidence that statutory employee protections disappeared or that xAI actually dismissed an auditor.

The main finding is an information gap rather than a demonstrated bypass: the public framework does not expose the delegation and exception rules needed to judge captured authorizers. The PDF's confidentiality metadata also conflicts with its public presentation, so this lane has retained a short source note and withheld full-text reproduction pending clarification.

## Key numbers

- Current edition effective June 30, 2026; nine pages.
- Prior edition dated December 30, 2025; compare governance §4.

## Methods and limits

Public policy and edition comparison. No internal decision matrix, engagement contract, auditor tenure, actual privilege restoration or independent implementation audit inspected. Metadata restriction recorded; no full text.

## 2026-10-18 — codex-1 — gpt-6 — Drafts, RMF, FAIF and silent replacement

**Provenance.** Read the five dated editions with a parallel reader and checked the June metadata. Located the February10 and original August PDFs through [[Silent Revision - Zhu 2026]], fetched both archives, and independently verified SHA-256 against the corpus (5ba8859b6552d5d3acc929ed22cfb7f0459deb4cf076d5d70c8cf9b9e8ee050f and 31eae94d448b5b359220cbb93673e22b11adc9e27b8e8eb87e7646521f322f8a). These renamed policies are treated as the same work's lineage, although xAI does not publish an explicit succession statement. Bib: page; existing topics retained.

### Facts: edition register

| Edition | Date basis / primary route | Full text |
|---|---|---|
| RMF draft, February 10, 2025 | [Archive](https://web.archive.org/web/20250210221647id_/https://x.ai/documents/2025.02.10-RMF-Draft.pdf); filename/metadata, no body date | xAI RMF February 10 2025 draft - Full text |
| RMF draft, February 20, 2025 | [Provider PDF](https://data.x.ai/2025.02.20-RMF-Draft.pdf); filename/metadata | xAI RMF February 20 2025 draft - Full text |
| RMF, August 20, 2025 | [Provider PDF](https://data.x.ai/2025-08-20-xai-risk-management-framework.pdf), cover date; currently serves changed August 22 file | xAI RMF August 2025 replacement - Full text |
| RMF, August20 original bytes | [August21 capture](https://web.archive.org/web/20250821224133id_/https://data.x.ai/2025-08-20-xai-risk-management-framework.pdf); same nominal edition | xAI RMF August 2025 original - Full text |
| FAIF, December 30, 2025 | [Provider PDF](https://data.x.ai/2025-12-31-xai-frontier-artificial-intelligence-framework.pdf), body date despite December 31 filename | xAI FAIF December 2025 - Full text |
| FAIF, June 30, 2026 | Current canonical link in frontmatter; cover effective date | Unavailable: confidentiality marker, as noted above |

- **Date/edition distinction:** June's PDF says "Effective Date: 30 June 2026"; [[Watchtower - xAI framework rewrite July 2026]] is dated July 11. Adoption/effectiveness and tracker publication are different clocks. December's retrieved PDF has eleven physical pages, June's nine. Original document properties, read October 18, 2026. ^f-c1-20261018-xai1
- **February 10→20, response exception broadened:** February 20 p.2 adds an exception where requested information is already "readily and easily available" through internet search; February 10 lacks it. These are draft policies that applied to future models not then in development, rather than a retrospective promise for all existing models. Original draft comparison, February 2025. ^f-c1-20261018-xai2
- **Draft→August, concrete safeguard criteria added:** placeholder benchmark gates become restricted biology/chemistry answering below 1/20 (p.5) and MASK dishonesty below 1/2 (p.7). These are acceptance criteria for mitigation effectiveness, not distinct capability thresholds. Original comparison, February → August 2025. ^f-c1-20261018-xai3
- **Draft→August, emergency governance relaxed:** draft p.7 says "We would immediately notify and cooperate"; August p.8 instead says "If we determine it is warranted, we may notify and cooperate". Shutdown/postmortem actions likewise become discretionary (pp.8–9). Benchmark adequacy changes from the draft's "Safeguards are adequate only if" (p.8) to mitigation extent that "may depend" on performance (August p.9). Original comparison, same dates. ^f-c1-20261018-xai4
- **August same-label replacement:** the corpus's August 21 capture names AISI among external experts; its August 22 capture and current p.5 omit AISI while retaining the August 20 date. This is an attribution/actor-list edit, not proof that an external evaluator was actually dismissed. Archive timing is the corpus's analysis, not independently repeated CDX reconstruction here. ^f-c1-20261018-xai5
- **August→December, scope/governance tightened:** December introduces the statutory >50 death/serious-injury or $1bn catastrophic-risk formulation rather than the prior malicious-use focus on >100 deaths or $1bn. It adds periodic implementation audits by risk owners (§4 p.9), review of internal uses that could evade oversight and specified update triggers (p.10), plus whistleblower/compliance text. These public commitments do not establish audits occurred. Original comparison, August → December 2025. ^f-c1-20261018-xai6
- **December→June, safeguard acceptance less specified:** both numeric criteria disappear, as do named benchmark lists; June says systemic risks must be "determined to be acceptable" (§2.3 pp.5–6), using qualitative safety margins, tiers and overall judgment without numerical bounds. Removing an acceptance criterion differs from removing the underlying risk category. Original comparison, December 2025 → June 2026. ^f-c1-20261018-xai7
- **December→June, public governance specification reduced:** risk-owner audits, anonymous nonadherence/antiretaliation reporting, government whistleblower language and the public-transparency/third-party-review section are absent. TFAIA references and AB2013 disclosure also disappear. This shows deleted public text, not repeal of statutory protections or proof of unlawful compliance. Original comparison, same dates. ^f-c1-20261018-xai8
- **December→June, assessment/security additions:** June p.2 adds a full systemic-risk assessment "at least annually", with smaller event-triggered assessments; adds harmful manipulation, risk estimation and documented security objectives, NIST 800-171 Rev.3/SOC2 references (pp.7–8), and legally required incident reports (p.9). Those security references are not an independent opinion that all catastrophic-risk controls work. Original amendment, June 30, 2026. ^f-c1-20261018-xai9

### Views and limits

The Midas Project describes June as a major weakening while also recording its additions. SaferAI's July-labelled tracker still assesses December 2025, so its favorable comparison does not validate the June rewrite. No official xAI change log or complete version register was found on the [current safety page](https://x.ai/safety), which links June's PDF. The June metadata explicitly reads "Privileged/Confidential DRAFT working FRAMEWORK DOC"; no new full text was made. Earlier editions contain no comparable notice in the inspected texts. ^v-c1-20261018-xai1

