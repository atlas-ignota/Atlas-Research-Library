---
type: source
kind: paper
title: "Frontier AI Auditing: Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies"
author: ["Brundage, Miles", "Dreksler, Noemi", "Homewood, Aidan", "McGregor, Sean", "Paskov, Patricia", "Stosz, Conrad", "Sastry, Girish", "Cooper, A. Feder", "Balston, George", "Adler, Steven", "Casper, Stephen", "Anderljung, Markus", "Werner, Grace", "Mindermann, Soren", "Mavroudis, Vasilios", "Bucknall, Ben", "Stix, Charlotte", "Freund, Jonas", "Pacchiardi, Lorenzo", "Hernandez-Orallo, Jose", "Pistillo, Matteo", "Chen, Michael", "Painter, Chris", "Ball, Dean W.", "O'Keefe, Cullen", "Weil, Gabriel", "Harack, Ben", "Finley, Graeme", "Hassan, Ryan", "Emmons, Scott", "Foster, Charles", "Reuel, Anka", "Treece, Bri", "Bengio, Yoshua", "Reti, Daniel", "Bommasani, Rishi", "Trout, Cristian", "Shamsabadi, Ali Shahin", "Dattani, Rajiv", "Weller, Adrian", "Trager, Robert", "Sevilla, Jaime", "Wagner, Lauren", "Soder, Lisa", "Ramakrishnan, Ketan", "Papadatos, Henry", "Murray, Malcolm", "Tovcimak, Ryan"]
issued: 2026-01-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.11699"
arxiv: "2601.11699"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution license (arXiv listing)"
tier: 1
areas: ["AI policy and governance", "AI security and control", "The field"]
topics: ["AI assurance professions and certification","AI auditor incentives and market levers","Third-party evaluation and audit of frontier AI"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Frontier AI Auditing: Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies

**Provenance.** An arXiv preprint: v1 on 16 January 2026, then v2 (22 January), v3 (27 January) and v4 (7 February 2026). The PDF title page says "January 2026". It is long: 54 pages of main text, with references and appendices running to about p. 115. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the v4 PDF: the title page, executive summary, §4.2, §5.1, §5.3 in full, §5.4–5.6, §6.1–6.2, Appendix G, the end of Appendix F and the acknowledgements. The importer checked every quote. §§1–3, §4.1, §4.3, §5.7–5.8, §6.3–7 and the other appendices were skimmed or not read. On 2026-10-12 the full-text pass read the whole main text (pp. 1–54), Appendices F and G and the acknowledgments in the v4 PDF. It checked every quote, page and number in Facts and Views and found no errors. It also updated the last Methods-and-limits bullet, which had said a full text was still wanted. The full text is an excerpt: the references, Appendices A–E and Appendix H are omitted. Full text: Frontier AI Auditing - Toward Rigorous Third-Party Assessment of Safety and Security Practices at Leading AI Companies - Full text.

**Who is behind it.**
- 48 authors, led by AVERI (the AI Verification and Evaluation Research Institute). Miles Brundage is the corresponding author.
- Other affiliations: GovAI, the Oxford Martin AI Governance Initiative, Transluce, METR, Apollo Research, Epoch AI, SaferAI, UL Solutions, the AI Underwriting Company, the Institute for Law and AI, the Foundation for American Innovation, Mila (Yoshua Bengio), and Stanford, Cambridge, Oxford, MIT and Yale.
- The title page says "inclusion as an author does not entail endorsement of all claims in the paper, nor does authorship imply an endorsement on the part of any individual’s organization", except for the corresponding author.
- No funding statement. The acknowledgements list only reviewers and editorial help.
- **Advocacy by prospective providers.** Several author organisations would sell or run the audits proposed here: AVERI, METR, Apollo, Transluce, SaferAI, UL Solutions and the AI Underwriting Company. The paper openly advocates for frontier AI auditing.

## Facts

- Definition: "frontier AI auditing ... rigorous third-party verification of frontier AI developers’ safety and security claims, and evaluation of their systems and practices against relevant standards, based on deep, secure access to non-public information" (Executive summary, p. 2). As of January–February 2026; original proposal. ^f1
- Four AI Assurance Levels (AALs) grade confidence in the auditor's conclusion, not how safe a company is: "an auditor could reach a high assurance conclusion that safety and security safeguards are very poor" (§5.3.1, p. 29). The levels run from AAL-1, "A time-bounded audit of a particular frontier AI system (typically a few weeks)", to AAL-4, "Continuous verification designed to detect active deception attempts" giving "“treaty-grade” confirmation" (§5.3.3, p. 30). ^f2
- What each level cannot detect. AAL-1: "Auditors take company representations largely at face value" (p. 33). AAL-2: "Auditors assume sampled areas are representative and the company is not actively deceiving them" (p. 33). AAL-3: "Auditors assume monitoring works as intended and at least one auditor is honest and competent" (p. 34). AAL-4: "No verification regime provides absolute guarantees" (p. 35). ^f3
- Readiness, as the authors' estimates in Table 3 (pp. 31–32). AAL-1: "Achievable now; early pilots already conducted". AAL-2: early to mid-2026, requiring investment in IP protection and standard methods. AAL-3: "possibly early 2027 if significant investments begin soon". AAL-4: "possibly late 2027 if significant investments begin soon". ^f4
- Costs, "with very high uncertainty": "AAL-1 engagements could cost around $300,000–$600,000"; "AAL-2 engagements might cost around $1,000,000 or more"; AAL-3 or AAL-4 "could cost several million dollars annually" (§5.3.4, p. 35). These are rough estimates, not market prices. ^f5
- State of practice "as of December 2025": "Most evaluators receive only black-box API access", and "Evaluators depend on companies’ goodwill for access and sometimes funding, creating potential conflicts of interest" (§4.2, pp. 21–22). They count METR's review of Anthropic's sabotage risk report "among the first AAL-1 audits" (§4.2, p. 22). ^f6
- Funding today: "AI assessment organizations are generally funded by a combination of philanthropy and frontier AI company payments" (Appendix G, p. 112). Evidence on alternatives "remains limited (with few exceptions, such as [326])". Reference [326] is the Gujarat field experiment, [[Truth-telling by Third-party Auditors and the Response of Polluting Firms - Experimental Evidence from India]]. They "do not recommend any specific payment model at this stage" (Appendix G). ^f7
- Payment and independence: "payment should not depend on audit results [169]". Reference [169] is [[AEF-1 - Minimum Operating Conditions for Independent Third Party AI Evaluations]]. The authors add that "progress toward alternatives should be made by the end of 2026" (§5.6, p. 40). Footnote 20 notes material-revenue thresholds of "typically 10% or 15% of a firm’s annual fees" in other fields. It warns that frontier AI is so concentrated that these may be hard to meet. ^f8
- Out of scope: "Structural risks arising from how AI systems reshape systems, incentives, and environments in which they are deployed [123] are not a design target of our risk list" (§5.1, p. 25). Examples given are skill atrophy, economic transformation and grid dependence. ^f9
- Ecosystem size, repeating public sources: "METR employs approximately 21–50 staff and Apollo Research approximately 15–20". The UK AI Security Institute "reports over 100 technical staff and £66 million in annual funding" (Appendix F, footnote 40, p. 111). ^f10

## Views

- **Brundage et al.: transparency is not enough; deep third-party access is needed.** "third parties are right to be skeptical of companies “checking their own homework”" (Executive summary). They recommend "AAL-1 as a baseline for frontier AI generally, and AAL-2 as a near-term goal for the most advanced subset of frontier AI developers" (Executive summary). ^v1
- **The authors: audit the whole company, not just the model.** Audits should cover "internal deployment of AI systems, information security practices, and safety decision-making processes" (Executive summary). They should produce "Living assessments, not stale PDFs", with findings "automatically deprecated when key underlying assumptions no longer hold" (Executive summary). ^v2
- **The authors: private auditors under public oversight.** They prefer a private ecosystem, which "would also avoid relying entirely on governments to have the technical expertise, capacity, and agility" (Executive summary). Recommendation 2: "Policymakers should implement a PCAOB-style non-profit “auditor of auditors”" with government-approved standards and the power to revoke accreditation (§6.1, p. 46). To limit capture, its board should include "significant representation from outside both sectors" (§6.1). ^v3
- **The authors: top assurance is not yet possible, and may be needed for treaties.** "AAL-3 appears (at least) very difficult today and AAL-4 appears infeasible today, making research and pilots on each a priority" (§5.3.4). "AAL-4 audits may ultimately be needed for very high-stakes purposes such as verifying US–China cooperation on baseline AI safety and security standards" (§5.3.3, p. 34). ^v4
- **The authors: the gravest risk is rubber-stamping.** "When auditors compete for contracts awarded by the companies they evaluate, there is a significant risk that auditing devolves into “rubber stamping,” as occurred in financial auditing prior to the 2008 crisis." Insurers and regulators are flagged as better principals (Appendix G). ^v5

## Summary

This is the most developed blueprint so far for auditing frontier AI developers. Its target is the company, not only a model: misuse, unintended behaviour, information security and "emergent social phenomena", across systems, hardware and governance. Its design principles are: organisation-level scope; graded assurance; deep but secure access; continuous, "living" assurance; independent, accredited auditors; rigorous methods; and clear reporting.

The core contribution is the AI Assurance Level ladder. Each level states what it can and cannot detect. AAL-1 and AAL-2 catch errors and negligence but assume the company is not lying. AAL-3 aims at concealment but trusts the monitoring. AAL-4 is meant to defeat deliberate deception, like arms-control verification. The authors judge AAL-1 achievable now and AAL-2 in 2026, and give only tentative 2027 dates for AAL-3 and AAL-4. Their rough costs are hundreds of thousands of dollars for AAL-1 and millions per year at the top.

Eight recommendations follow:
- fund public tracking of audit quality;
- create a PCAOB-style "auditor of auditors";
- accredit auditors;
- grant targeted safe harbours;
- settle insurance coverage of AI risks;
- require audits in public procurement;
- invest in auditability R&D;
- pilot AAL-3 and AAL-4.

The paper is frank about the money problem. Assessors today live on philanthropy and lab payments, and "auditee pays" invites rubber-stamping. But the authors recommend no payment model, citing only the Gujarat experiment as hard evidence.

This is the reference design for an independent verification layer over frontier labs. It links AEF-1, which covers independence of single evaluations, to treaty-grade verification. Note what it is not: an empirical test that audits catch failures. It is also written largely by organisations that would supply audits. Structural risks are explicitly out of scope.

## Key numbers

- 48 authors; v1 16 Jan 2026, v4 7 Feb 2026 (arXiv listing).
- 4 assurance levels; 8 recommendations (Figure 2).
- AAL-1 about $300k–600k per engagement; AAL-2 about $1M or more; AAL-3/4 several million dollars a year (§5.3.4).
- Readiness: AAL-1 now; AAL-2 early to mid-2026; AAL-3 possibly early 2027; AAL-4 possibly late 2027 (Table 3).
- Material-revenue thresholds elsewhere: 10% or 15% of annual fees (§5.6, footnote 20).
- METR about 21–50 staff, Apollo about 15–20; UK AISI over 100 technical staff and £66M a year (Appendix F, footnote 40).

## Methods and limits

- A normative design paper. Its evidence comes from analogies to financial audit, aviation, nuclear power and arms control, and from the authors' survey of practice up to December 2025. It runs no test of whether audits change outcomes.
- The AAL boundaries, readiness dates and costs are the authors' judgements, which they label uncertain.
- The payment-model problem is identified and left open. The only empirical anchor cited is a bundled non-AI field experiment (f7).
- Authored largely by would-be audit providers and allied researchers. Authorship does not imply endorsement of every claim.
- Out of scope: structural and societal-systemic risks (f9).
- The importer read the paper only in part (see Provenance). The full-text pass later read the whole main text and Appendices F and G. Appendices A–E and H were not read for this note.

## 2026-10-16 supplement — codex-1 — gpt-6

**Provenance.** Read v4's §4.1, §5.6/footnote 21 and Appendix E.6, printed pp.102–103, with their references. Reran arXiv bibliography; title matches and no retraction flagged. Appendix E.6 was outside the earlier source note's reading scope and existing full-text excerpt. This supplement does not imply the excerpt now includes it.

### Facts

- Appendix E.6 explicitly applies Enron, Wirecard, consulting conflicts, client dependence and PCAOB criticism to frontier auditing, while distinguishing expectations of fraud-free accounts from the mandate for "reasonable assurance" (pp.102–103; original synthesis, January–February 2026, repeating financial histories rather than measuring new failures). Its Enron fee comparison and other historical figures were not independently verified in this pass and are not imported here. ^f-c1-20261016-1
- Footnote21 says requiring "lead auditors to sign their findings" improved results (§5.6 p.41). The empirical citation is Carcello and Li 2013, [10.2308/accr-50450](https://doi.org/10.2308/accr-50450), not an AI experiment. The cited study remains a lead, not independently read in this pass. ^f-c1-20261016-2

### Views

- Brundage et al. describe financial audits as having a "weak track record" for deliberate-fraud detection and recommend either expressly bounding deception coverage or funding deeper access, testing and disincentives for misrepresentation (Appendix E.6 p.103). This is the authors' transfer argument, not a calibrated frontier-AI detection probability. ^v-c1-20261016-1

### Relevance and limits

The paper does engage the financial-failure record directly. Its historical examples and incentive mechanisms should be read alongside the newly retained PCAOB, GAO and empirical studies. It supplies no identified AI-audit sensitivity, causal developer-behavior effect or independently verified closure rate. Existing author/provider interests noted above remain relevant.
