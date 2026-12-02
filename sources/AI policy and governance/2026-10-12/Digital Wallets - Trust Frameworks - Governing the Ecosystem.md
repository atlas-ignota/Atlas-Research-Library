---
type: source
kind: report
title: "Digital Wallets: Trust Frameworks - Governing the Ecosystem"
author: ["Tullis, Christopher", "Cooper, Adam", "Black, David", "World Bank"]
issued: 2026-07-01
publisher: "World Bank"
link: "https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099070126072023510"
report-number: "Digital Wallet Policy Note Series No. 2; World Bank report no. 212102"
accessed: 2026-10-12
license: "© 2026 The World Bank, some rights reserved; may be reproduced in whole or in part for noncommercial purposes with full attribution"
tier: 2
areas: ["AI policy and governance", "Epistemics and persuasion"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Digital Wallets: Trust Frameworks - Governing the Ecosystem

**Provenance.**
- A World Bank policy note, the second in its Digital Wallet Policy Note Series.
  - No. 1, "Digital Wallets: A New Paradigm", is cited in footnote 2.
  - No. 3, on implementation, is announced.
- The date (1 July 2026) and report number (212102) come from the World Bank Documents & Reports metadata. The document itself shows "© 2026". There is no DOI.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole PDF with `fetch-source`; the documents page only renders with scripts, so the importer took the PDF address from the World Bank documents API. The extracted text scatters the printed page numbers, so locations are given by section.
- All four of the dot's quotes held. So did its paraphrase that auditors are paid by participants. The dot's unattributed judgements were removed.
- Lowered from tier 1 to 2: practical guidance for governments, not research.

**Who is behind it.**
- Authored by Christopher Tullis, Adam Cooper and David Black "under the leadership of Stela Mocan". Five named expert peer reviewers.
- Developed by "the Digital & AI Vice Presidency, WBG, with the support of the Digital Public Infrastructure & Services Umbrella Multi-Donor Trust Fund (DPI TF)". The trust fund's work is made possible by "the Gates Foundation, UK International Development, French Government, Norwegian Agency for Development Cooperation, and Omidyar Network" (About Us).
- The fund "aims to increase the adoption and productive use of safe, inclusive, and interoperable digital building blocks". The note therefore argues for wallet adoption with governance attached, not for or against wallets as such.
- Its wallet-less examples (the Philippines, Togo, Benin) are deployments "supported by the World Bank’s ID4D initiative" (Box 1). The Bank is describing its own projects.

## Facts

- **Valid but fraudulent credentials.** If the person is not properly identified at issuance, "the result can yield a perfectly valid credential in the technical sense— valid keys, usable data, verifiable signatures—that is nevertheless fraudulent" (Introduction › Motivation). ^f1
- **Five layers.** "This paper proposes a five-layer model for a trust framework": strategy, technology, scheme rules, compliance and agreements (Trust Framework Design; Figure 1). This is a design taxonomy, not an evaluated intervention. ^f2
- **Three levels of interoperability.**
  - The levels are credential portability, signature verifiability and legal recognition (Interoperability Considerations; Figure 2).
  - Portability "does not yet guarantee trust in their authenticity or integrity" (Level 1).
  - "Legal recognition is the final, and most complex, layer" (Level 3).
  ^f3
- **Compliance and who pays auditors.**
  - Compliance can rest on self-regulation, ex ante assessment or ex post assessment. There are also "ongoing supervision and enforcement operations that complement conformity assessment" (Layer 4. Compliance).
  - "CABs are typically remunerated by the scheme participants". Accreditation of auditors is the stated safeguard of their integrity (same section).
  ^f4
- **EU accreditation choices.**
  - "10 of 30 participants in the EUDI Framework have elected to mandate a domestic accreditation body", with "the remaining 19 countries choosing to rely on auditors of other EU member states" (Roles and Responsibilities). Footnotes 8–9 list the 10 and the 19 "as of July 2025".
  - The counts sum to 29, not 30. This repeats EU data; the original source is not named.
  ^f5
- **Small schemes can start light.**
  - For closed groups, "a fully fledged compliance infrastructure ... may not be required to ensure trust in wallets and credentials" (Do you need a trust framework?).
  - Table 3 is an "Indicative model" of four phases. It runs from a pilot with compliance regime "none" and an MoU to international legal recognition under an international agreement (Iterative approaches).
  ^f6
- **Credentials without a wallet.**
  - "Without a secure wallet to protect keys or bind credentials to a known user, the verifier cannot know whether a credential rightfully belongs to the person presenting it" (Box 1).
  - Signed-QR national IDs in the Philippines, Togo and Benin use an embedded photo for in-person checks (Box 1).
  ^f7

## Views

- **Tullis, Cooper and Black: trust is institutional.**
  - Their starting point is that "technology alone does not create trust" (Introduction).
  - First lesson: "Trust does not emerge organically from technology deployment. It must be governed, audited, supervised, and legally recognized" (Conclusion).
  - They reason from the issuance-fraud scenario above. They give no causal evidence on which arrangements work best.
  ^v1
- **The authors: build iteratively.** "countries need not implement a fully-fledged trust framework from day one". Compliance regimes, accreditation and formal agreements are added as ambition and risk grow (Conclusion, lesson 3). ^v2
- **The authors: tier assurance and liability.** Large frameworks should "standardize not one but multiple levels of assurance". Liability can shift with the assurance level used, as in card payments and e-signatures (Layer 3. Scheme rules). ^v3

## Summary

The note asks how governments should govern digital-wallet ecosystems: wallets, credential issuers, verifiers and the supporting trust services. Its answer is a "trust framework". The central argument is that cryptography only proves that a credential is intact and that it came from a given key. It cannot prove that the issuer identified the right person at enrolment. A credential can be technically perfect and still fraudulent. So reliance across institutions and borders depends on rules, audits, supervision and legal liability.

The note proposes five layers:
- a strategy (vision, scope, financing, legal basis, risk);
- technology standards (for example ISO mDL, OpenID for credential issuance and presentation, W3C VCs, SD-JWT);
- scheme rules (onboarding, levels of assurance, liability);
- a compliance regime (self-regulation, ex ante or ex post audits by accredited conformity assessment bodies, supervision and enforcement);
- binding agreements.

Interoperability comes in three steps: data portability, cross-scheme signature verification (in practice, aligned PKIs) and legal recognition through aligned assurance levels, liability rules and mutual-recognition agreements. The note stresses that small or closed schemes can start with minimal rules and add audits and legislation later. It suggests reusing existing national accreditation bodies, financial-sector identity rules and UNCITRAL model laws.

The note is a governance checklist that also applies to personhood credentials. A zero-knowledge proof over a credential is only as good as the issuer's identity proofing and the regime that audits it. Note the incentive problem the note itself records: auditors are usually paid by the parties they audit. The note offers no empirical evaluation of outcomes.

## Key numbers

- Five framework layers (Trust Framework Design; Figure 1). Three interoperability levels (Interoperability Considerations; Figure 2). Four phases in the indicative build-out (Table 3).
- EUDI: 10 of 30 participants mandate a domestic accreditation body and 19 rely on other states' auditors, as of July 2025 (Roles and Responsibilities; footnotes 8–9). The counts do not sum to 30.
- More than 40 countries have adopted legislation based on or influenced by the UNCITRAL Model Law on Electronic Signatures (Regulatory frameworks; repeats UNCITRAL status data).

## Methods and limits

- **Not an evaluation.** This is policy guidance built on practitioner experience and examples (the EU's EUDI framework, card-payment rules, ID4D deployments). There is no data on fraud or exclusion under different governance designs.
- **Interested funders and sponsor.** The donor trust fund exists to increase adoption of digital public infrastructure, and some examples are World Bank–supported projects.
- **Little on AI.** AI appears only in passing: wallets increasingly integrate "AI-assisted interactions" (Conclusion). Agents and personhood are not discussed.
