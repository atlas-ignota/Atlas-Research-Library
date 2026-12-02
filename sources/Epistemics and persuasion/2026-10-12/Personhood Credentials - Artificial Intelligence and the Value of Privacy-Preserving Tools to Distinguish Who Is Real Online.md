---
type: source
kind: paper
title: "Personhood credentials: Artificial intelligence and the value of privacy-preserving tools to distinguish who is real online"
author: ["Adler, Steven", "Hitzig, Zoë", "Jain, Shrey", "Brewer, Catherine", "Chang, Wayne", "DiResta, Renée", "Lazzarin, Eddy", "McGregor, Sean", "Seltzer, Wendy", "Siddarth, Divya", "Soliman, Nouran", "South, Tobin", "Spelliscy, Connor", "Sporny, Manu", "Srivastava, Varya", "Bailey, John", "Christian, Brian", "Critch, Andrew", "Falcon, Ronnie", "Flanagan, Heather", "Duffy, Kim Hamilton", "Ho, Eric", "Leibowicz, Claire R.", "Nadhamuni, Srikanth", "Rozenshtein, Alan Z.", "Schnurr, David", "Shapiro, Evan", "Strahm, Lacey", "Trask, Andrew", "Weinberg, Zoe", "Whitney, Cedric", "Zick, Tom"]
issued: 2024-08-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2408.07892"
arxiv: "2408.07892"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 1
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5; full-text pass by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Personhood credentials: Artificial intelligence and the value of privacy-preserving tools to distinguish who is real online

**Provenance.**
- An arXiv position paper. Version 1 is dated 15 August 2024. The version read is v4 (17 January 2025); its title page says "August 2024".
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the executive summary, §2 (definition and requirements), §3.3 (delegation to AI agents), §§4–5 (challenges and next steps), the acknowledgements and Appendix D (ecosystem design), and checked every quote. §1, §§3.1–3.2 and Appendices A–C were not read in full.
- The paper is CC BY 4.0 and is the reference definition of personhood credentials (PHCs); its full text is now in the library (see the end of Provenance).
- A separate, later user study builds on it: [[Personhood Credentials - Human-Centered Design Recommendation Balancing Security, Usability, and Trust]].
- On 2026-10-12 the full-text pass read the whole v4 PDF (63 pages), checked every quote in Facts and Views, and corrected two page references: f3's Executive Summary quote is on p. 3, not p. 2, and v3's §3.3 text and footnote 77 are both on p. 21, not pp. 21–22.
- Full text: Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online - Full text.

**Who is behind it.**
- **Authors.** 32 authors from AI labs, identity-technology builders, civil society and universities (title page):
  - AI labs: OpenAI (Adler, Hitzig, Schnurr) and Microsoft (Jain).
  - Identity-technology builders: SpruceID, Digital Bazaar, Mina Foundation, a16z crypto, the Decentralized Identity Foundation, the eGovernments Foundation and OpenMined.
  - Civil society: the Collective Intelligence Project (Siddarth), Partnership on AI, Berkman Klein Center, Tucows and the American Enterprise Institute.
  - Universities: Oxford, MIT, Harvard Society of Fellows, UC Berkeley and University of Minnesota Law School.
  - Adler, Hitzig and Jain are the corresponding authors.
- **Interests.** Several authors' organisations build credential infrastructure and could benefit from PHC adoption.
- **Tools for Humanity.** The acknowledgements thank Sandro Herbig of Tools for Humanity. Footnote 123 says Tools for Humanity "led the initial development of Worldcoin / World ID". It adds that its co-founder Sam Altman "is also co-founder and CEO of OpenAI", the employer of three authors. "This paper is not an endorsement of World ID or any specific personhood credential or proof-of-personhood system."
- **Disagreement among authors.** The authors say coauthors disagree on "roots of trust" (government ID, webs of trust, biometrics) and on global versus regional enrolment. The paper "should not be read as implying the full point of view of any particular coauthor" (Acknowledgments).
- **Funding.** No funding statement appears.
- **Related work.** Siddarth also co-wrote [[Checks and Balances to Empower Citizens in an Automated Society]], whose area 7 asks for proof-of-personhood work.

## Facts

- Definition: a PHC certifies that an issuer "believes its holder to be a real person who has not received a credential from them previously" (§2, p. 13). ^f1
- Two requirements (§2.1, p. 14):
  - "Credential limits (1 credential per person per issuer)", with expiry or regular re-authentication to limit transfer and theft;
  - "Unlinkable pseudonymity": use is untraceable by the issuer and unlinkable across services "even if service providers and issuers collude".
  ^f2
- Resistance to AI rests on enrolment: PHCs combine "verification techniques that have an offline component (e.g., appearing in-person, validating a physical document)" with cryptography. On that basis the authors state "PHCs are not forgeable by AI systems" (Executive Summary, p. 3). This is a design premise, not a tested result. ^f3
- Privacy scope: "PHCs are not a direct solution for commonplace tracking of users across the Internet" (§2.1, footnote 49, p. 14). ^f4
- Several issuers weaken per-person limits: with three accepted issuers, "someone could obtain up to three accounts by using one PHC from each issuer" (Appendix D.1, footnote 172, p. 62). ^f5
- AI agents: PHCs could "verify that AI agents are acting as delegates of real people", with suspension from a service as the sanction (§3.3, p. 21). Legal liability needs an identifiable principal, "which a PHC alone does not achieve" (footnote 76, p. 21). ^f6
- Threats the paper names (§4.4, pp. 25–26):
  - subversion by the issuer;
  - malicious service providers;
  - users who get multiple credentials by deceiving enrolment or through "theft or illicit purchase of other people’s credentials".

  "These threat models and considerations are by no means comprehensive" (p. 26). ^f7
- Existing proof-of-personhood scale, as reported by the authors from cited sources (footnote 114, p. 28):
  - Worldcoin "announced in July 2024 that it had reached 6 million signups";
  - Proof of Humanity had "roughly 17,000 members as of 2022".
  ^f8
- Access gap: "Around 850 million people worldwide do not currently have an official identification document" (footnote 82, p. 23). This repeats the paper's ref. [272], not read. ^f9

## Views

- **Adler, Hitzig, Jain et al.: bounded, multi-issuer ecosystems.** They "advocate for ecosystems that aim to bound the number of credentials obtainable by each person". They reject both unlimited credentials (no use against scaled abuse) and a single issuer (concentrated power, no choice) (Appendix D.1, pp. 60–61). ^v1
- **The authors: five next steps** for governments, technologists and standards bodies "in close consultation with the public" (§5, pp. 26–29):
  1. reexamine remote identity-verification standards against AI spoofing;
  2. measure the prevalence of deceptive accounts;
  3. set norms for agentic AI users of the Internet;
  4. invest in PHC pilots, for example built on digital driver's licences;
  5. encourage adoption, including to "promote their use in digital civic activities, like public comment processes".
  ^v2
- **The authors: voluntary verification may separate trustworthy from untrustworthy agents.** Suspension risk may "effectively signal which AI agents have trustworthy principals" even when verification is voluntary. They cite the "unraveling result" of disclosure theory (§3.3 and footnote 77, p. 21). This is an argument from economic theory, not evidence. ^v3
- **The authors: risks of their own proposal.** They name exclusion, chilled speech, concentrated issuer power and attacks (§4). For example: "Individuals who choose not to verify their personhood through PHCs might find their contributions discounted or even labeled as disinformation" (§4.2, p. 23). ^v4

## Summary

The paper argues that two AI trends will make online deception much worse: AI is becoming indistinguishable from people (content, avatars, agentic browsing), and it is becoming cheap to scale. Existing defences fail or invade privacy. CAPTCHAs, paid barriers, content detection, selfie and ID checks, and phone or email identifiers are each either not robust to capable AI, not inclusive, or not private.

The proposed answer is the personhood credential. An issuer, whether a government or another trusted body, checks once, using some offline evidence, that an applicant is a real person who does not already hold its credential. The holder can then prove to any service, through zero-knowledge proofs, that they hold a valid credential, without revealing who they are. Services can then:
- limit accounts or actions per person;
- keep banned users from returning;
- tell which AI agents are backed by real people.

The authors want several issuers, so that people can choose a root of trust and no issuer dominates. They accept that this lets one person hold a few credentials.

The paper is candid about the risks, but it remains a design and advocacy piece. The crucial gap is between "one credential per person per issuer" and "bounded influence per adversary". Determined actors can recruit real people, buy or steal credentials, compromise issuers, or let a credentialed human front for AI-run accounts. The paper notes that services must still detect delegation they prohibit (§4.2, footnote 92). How cheaply a working abusive account can be bought, and how fast abusers are detected and suspended, are the numbers that would settle effectiveness. The paper provides neither.

Related library notes:
- [[Contextual Confidence and Generative AI]], the earlier framework by Jain and Hitzig;
- [[Personhood Credentials - Human-Centered Design Recommendation Balancing Security, Usability, and Trust]], the first user study of PHCs;
- [[Why Speech Deepfake Detectors Won't Generalize - The Limits of Detection in an Open World]], which recommends PHCs in a layered defence.

## Key numbers

- 32 authors (title page).
- 2 foundational requirements, 3 claimed benefits, 4 challenge areas, 5 next steps (Executive Summary; §5, Table 2).
- About 850 million people without an official ID document; 3.3 billion without an official digital identity (footnotes 82 and 84, p. 23; both from ref. [272]).
- Worldcoin: 6 million signups (July 2024). Proof of Humanity: about 17,000 members (2022). Idena: "on the order of several thousand members as of April 2022" (footnote 114, p. 28).
- Three accepted issuers allow up to three accounts per person per service (Appendix D.1, footnote 172).

## Methods and limits

- A position paper: no experiment, no prototype evaluation, no security proof, no cost estimate.
- The claim that PHCs are "not forgeable by AI systems" depends on the enrolment process. It does not cover credential markets, coercion, insider issuance or delegation by real holders.
- Benefit estimates are qualitative, and the threat model is declared incomplete.
- The ecosystem and market figures are 2022–2024 snapshots.
- Large author list with commercial and institutional stakes in credential infrastructure. A disclosed tie runs from OpenAI's CEO to World ID through Tools for Humanity.
