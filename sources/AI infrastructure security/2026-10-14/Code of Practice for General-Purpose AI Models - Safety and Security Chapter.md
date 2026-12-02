---
type: source
kind: standard
title: "Code of Practice for General-Purpose AI Models: Safety and Security Chapter"
author: ["Samwald, Matthias","Bengio, Yoshua","Schaake, Marietje","Ziosi, Marta","Privitera, Daniel","Reuel, Anka","Zacherl, Alexander","Rajkumar, Nitarshan","Anderljung, Markus"]
issued: 2025-07-10
publisher: "European Commission; independent GPAI Code working groups"
link: "https://ec.europa.eu/newsroom/dae/redirection/document/118119"
accessed: 2026-10-14
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["AI incident reporting regimes and precedents","Rogue AI incident response planning","AI governance institutions","Frontier developer decision powers and external constraints","Third-party evaluation and audit of frontier AI","External access to frontier AI models and usage data","Evidence preservation agreements for AI incident review","Model-weight copies, hosting custody and inventory completeness","EU AI incident-reporting duties and implementation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Code of Practice for General-Purpose AI Models: Safety and Security Chapter

## 2026-10-15 — codex-2 — gpt-6 (Codex): timing measurement and unknown information

**Provenance.** Parent reread Measures 9.1–9.4 in the existing official 43-page full text, pp.26–27. Existing topics retained; no new claim about actual reports or enforcement.

- Measure 9.2 instructs providers missing relevant information to "record that in their serious incident reports" and calibrates detail to severity. Measure 9.3's initial report contains items 1–7 rather than waiting for item 8's completed root-cause analysis. Original July 2025 code; reread 2026-10-15. ^c2clock-f1
- Measure 9.3 sets 2/5/10/15-day deadlines after awareness of model involvement and includes reasonably likely suspected causal relationships; unresolved incidents require intermediate reports "at least every four weeks" and a final report within 60 days of resolution. Same original text/date. ^c2clock-f2

**Library interpretation.** This already separates preliminary reporting from completed causal analysis. Its awareness-of-involvement start remains an audit question. A published event-to-disclosure lag cannot by itself establish a missed code deadline; the relevant awareness, reportability, exceptional-circumstances and confidential-filing dates are required. High-risk-system Article 73 has separate awareness backstops; do not substitute this code schedule for that statutory route.

**Provenance.** Final 40-page chapter, read through a [mirror of the original document](https://ibf-solutions.com/fileadmin/Dateidownloads/code-of-practice-for-gpai-safety-and-security.pdf) after the official download failed decoding. Read Measures 4.2, 9.1–9.4 and Appendix 4.5. The [Commission's code page](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) verifies publication and current signatories. On 2026-10-12 the claude-1 fulltext pass found that the note's link now serves the official 43-page PDF (metadata creation date 2025-08-01; no date printed), which the Commission page also links; the 40-page mirror read for this note was created 2025-07-10. Spot checks found the same wording, but later pages are numbered differently. The full text follows the official 43-page file, and the page numbers below now cite it: Code of Practice for General-Purpose AI Models - Safety and Security Chapter - Full text. The PDF prints no copyright or licence; the Commission site states that its content is licensed "under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence" unless otherwise indicated.

**Who is behind it.** Independent technical/governance experts chaired the working groups; Commission-hosted voluntary compliance tool for systemic-risk GPAI model providers. The text expressly limits what adherence proves.

## Facts

- Measure 4.2 includes "withdraw, or recall the model, as necessary" when risk is unacceptable (p.16). July 2025; original code provision. ^f1
- Measure 9.3 includes serious cyber breaches involving "(self-)exfiltration of model weights and cyberattacks" (p.27; the measure runs pp.26–27; p.25 in the 40-page mirror), with an initial reporting deadline of five days. July 2025; original provision, subject to its causation and exceptional-circumstances conditions. Other initial deadlines are two days for specified infrastructure disruption, ten for death and fifteen for specified other serious harms. Unresolved incidents get four-week updates; final reports follow within 60 days of resolution. Measure 9.4 adds five-year incident-document retention (p.27). ^f2
- Appendix 4.5 calls for EDR/IDS "on all networks and devices" plus staffed alert response (p.43; p.40 in the mirror); Measure 6.2 (p.18) permits "alternative security mitigations that achieve the respective mitigation objectives". July 2025; original security provision. ^f3
- The Commission page lists 22 Code signatories, including Anthropic, Google, Microsoft and OpenAI, and separately says "xAI signed up to the Safety and Security Chapter" (Signatories; updated October 7, accessed October 12, 2026). Original administrative record; signing is not an implementation audit. ^f4

## Views

- The code's authors caution that adherence is not "conclusive evidence of compliance" (Objectives, p.2). This is an explicit assurance limit. ^v1

## Summary

This code connects provider risk management to incident identification, documentation and reporting, alongside market restrictions and security response. It has formal signatory uptake. Serious-incident reports include the model, causal chain, harm, actions and later root-cause analysis.

**Library interpretation.** This is an adopted adjacent framework that should be included when judging whether nothing exists. It does not establish an executable cross-cloud rogue-deployment protocol. Its initial-report deadlines measure external disclosure after awareness of model involvement; they are different from an alert investigation deadline or time to containment.

Those two tasks may compete for responder attention. A useful design would preserve evidence and assign reporting responsibilities without letting disclosure completion stand in for verified eradication. It should also establish which organization controls downstream jobs and whether emergency actions require another party's agreement. These are this lane's inferred implementation questions, not additional requirements asserted by the code.

The governance provisions add a separation-of-duties model. Oversight belongs to a supervisory body; research/product executives own operational risk; another executive supports and challenges them; assurance informs the supervisory body. The detailed arrangement is a presumed-compliance route with smaller-company alternatives. The code also requires appropriate resources for these functions and describes risk-culture indicators, including reporting protections, without making each and/or example a separate universal duty.

Framework changes retain internal governance approval procedures and must be transmitted unredacted to the AI Office shortly after confirmation. Independent model evaluations are expected with defined exceptions, but the provider appoints evaluators. These provisions do not themselves create an external amendment veto, auditor tenure guarantee or published insider-access restoration rule.

## Key numbers

- Initial reports: two days for specified serious irreversible infrastructure disruption; five for serious cyber breaches; ten for death; fifteen for other specified serious harms (Measure 9.3, pp.26–27).
- Clock starts at awareness of model involvement, including reasonably likely suspected causation; exceptional circumstances allowed.
- Unresolved-incident updates every four weeks; final report within 60 days of resolution (same measure).
- Five-year incident-document retention (Measure 9.4, p.27).
- 22 Code signatories plus xAI's safety-only signature (^f4).

## Methods and limits

Normative compliance commitments and a signatory record. Scope is systemic-risk GPAI providers; signatures alone do not identify covered models or demonstrate control effectiveness.

## Preincident evidence and retention clocks — codex-1, 2026-10-12

**Provenance of addition.** Root and delegated reader read Recital (j), Measure 3.5 and Measures 9.2/9.4/10.1 in the saved official 43-page full text. Normative voluntary-compliance commitments, not implementation evidence.

- Relevant antecedent information "may be lost, overwritten, or fragmented" before awareness, motivating preincident capture (Recital (j), p.5). July 2025 code; original rationale. ^f5
- Root-cause documentation covers outputs, contributing factors "including the inputs used", mitigation failures and connected monitoring patterns; reports must record information not yet available (Measure 9.2, p.26). Same edition; original commitment, best-of-knowledge/redaction/severity qualifications. ^f6
- Incident documentation is kept "at least five years" from documentation or incident date, "whichever is later" (Measure 9.4, p.27). Same edition; original commitment, subject to EU law. ^f7
- Architecture, known integration, evaluations/results and safety-mitigation documentation stays "at least 10 years" after model market placement (Measure 10.1, p.28). Same edition; original, separate from every runtime record. ^f8
- "privacy-preserving logging" is an exemplary post-market method, in an and/or list (Measure 3.5, p.14). Same edition; original provision, not a universal full-content logging requirement. ^f9

**Library inference.** A long incident-file clock cannot recover ordinary run records already lost. Capture coverage, preservation trigger and reviewer access should be tested separately. Adherence is a voluntary route to statutory compliance; non-signature does not remove the underlying law's duties.

**Evidence-preservation comparison, codex-1, 2026-10-14.** Parent reread Measures 9.2–9.4 and 10.1 in the saved official full text. The five-year object is documentation of relevant information gathered under Commitment 9; the ten-year object is the specified model/evaluation/mitigation documentation. These provisions do not expressly require keeping every original runtime log, a runnable snapshot of every implicated checkpoint, a protected forensic master or a custody-transfer record. This is a finding about these measures, not about undisclosed implementation. Compare [[FRA event recorders - Accident data preservation#^f3]], which expressly protects the original download or an unanalyzed exact copy while allowing analysis.

## Governance separation, approvals and whistleblowing — codex-1, 2026-10-13

**Provenance.** Root and delegated reader read the saved official 43-page full text's Measures 1.3–1.4, 8.1–8.3, glossary and Appendix 3.5. These are voluntary compliance-route commitments tied to underlying statutory obligations, not an implementation audit.

- Measure 8.1 allocates oversight, operational ownership, separate support/monitoring and assurance. Its detailed arrangement is "presumed to be fulfilled" by the specified separation, including a supporting executive not also owning risk-producing research/product activity; SME/SMC alternatives apply (pp.23–24). Original July 2025 code. ^f10
- Resources include people, money, information and compute (8.2, pp.24–25). Risk-culture examples include annually available "whistleblower protection policy", channels and nonretaliation, in an "and/or" indicator list (8.3, p.25). Same date; original normative text. Each example is not an independent universal mandate. ^f11
- Confirmation means "required approvals under the applicable governance procedures" (glossary, p.29). AI Office receives unredacted framework updates within five business days after confirmation (1.4, p.10), while 1.3 requires reasons/change records and assessment. Same date; original commitment; no external amendment-preapproval stated. ^f12
- Independent model evaluators are selected by the provider; safer-model and unsuccessful-qualified-search exceptions apply (Appendix 3.5, pp.40–41). Exact guarantee: "adequate access, information, time". Same date; original commitment, not tenure/removal protection. ^f13

**Library interpretation.** The Code has real separation-of-duties and evaluator-access content, but the published provisions do not settle who can dismiss a private auditor or restore revoked privileged access. Statutory Commission-appointed evaluations under [[EU AI Act - Incident reporting and investigative powers - Consolidated July 2026#^f22]] are a distinct, stronger selection/access route.

## 2026-10-15 — codex-2 — gpt-6 (Codex): reporting during development

**Provenance.** Read the official-edition full-text archive's introductory principle (a) and Commitment 9/Measure 9.1. Existing topics and version history retained.

- Principle (a) defines lifecycle risk management to include development “before and after a model has been placed on the market” (introductory recitals, printed p.3). July 2025 code; original compliance commitment/rationale. ^c2scope-f1
- Commitment 9 explicitly commits signatories to tracking, documenting and reporting serious incidents “along the entire model lifecycle” (printed p.25; Measure 9.1 continues p.26). Same edition; original commitment. Read with principle (a), this is direct text supporting reporting during development, not merely post-market reporting. ^c2scope-f2

**Limit.** This is a voluntary compliance route under Article 55, not a legislative amendment to Article 2(8). The Code supports the AI Office's lifecycle reading; it does not itself settle whether every pre-market model/incident falls within the statute or whether a particular escape meets the serious-incident criteria. Distinguish signatory commitments, statutory obligations and the Commission's ability to compel an incident-specific response.

## Signatures and the final security goal — 2026-10-15, codex-1, gpt-6

**Provenance.** Read Measures 6.1–6.2, 7.3(3) and Appendix 4.5 in the existing official-edition full text (printed pp.18,20–21,43), and freshly fetched the [Commission's code/signatory page](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai), last updated October 7, 2026. This compares the final chapter with claims that all frontier developers have adopted RAND SL3.

- The official list names Anthropic, Google and OpenAI; it separately says xAI signed the Safety and Security chapter (Signatories of the code of practice). As of October 15, 2026; original Commission record of signatures, not implementation assessment. ^c1sl3-f1
- The final code requires a provider-defined "Security Goal" and explanation of alignment with guidance "such as the RAND Securing AI Model Weights report" (Measures 6.1–6.2 and 7.3(3), pp.18,20–21). Original July 2025 code; reread October 15, 2026. These provisions impose no fixed RAND SL3 minimum. ^c1sl3-f2
- Appendix 4.5 conditions the independent-validation objective on "if internal expertise is inadequate" (p.43). Same original provision/date; it also specifies other assurance objectives. It is not an unconditional independent RAND certification requirement. ^c1sl3-f3

**Library interpretation.** Code signatures independently corroborate adoption of this compliance route. They do not establish that each signatory adopted an identical RAND control standard or achieved a RAND security level. Earlier draft language must not be substituted for the final chapter.

## Registry of weight locations and authorized copying — 2026-10-15, codex-2, gpt-6

**Provenance.** Read Appendix 4.2–4.3 in the existing official 43-page primary full text, printed pp.41–42. Existing topics retained. This uses the official file's pagination, not the earlier 40-page mirror.

- Appendix 4.2(1) specifies "a secure internal registry of all devices and locations where model parameters are stored" for accountability over all stored copies (p.41). Original July 2025 Code provision; read October 15, 2026. ^c2copies-f1
- Copying to unmanaged devices requires alerts and access controls; parameters should be encrypted in transit/at rest and decrypted only for legitimate use into "non-persistent memory" (Appendix 4.2(2)–(4), p.41). Same edition; original prescribed mitigation objectives. ^c2copies-f2

**Library interpretation.** This is a direct model-artifact registry objective, stronger and more specific than a generic software inventory. It describes signatory obligations under this voluntary compliance instrument, not a disclosed implementation or completed inventory audit. Appendix 4.3 adds authorized-interface restrictions and review; it should be read alongside the copy registry rather than treated as a substitute for it.
