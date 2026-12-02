---
type: source
kind: paper
title: "Personhood Credentials: Human-Centered Design Recommendation Balancing Security, Usability, and Trust"
author: ["Ide, Ayae", "Sharma, Tanusree"]
issued: 2025-02-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.16375"
arxiv: "2502.16375"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 3
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Personhood Credentials: Human-Centered Design Recommendation Balancing Security, Usability, and Trust

**Provenance.**
- An arXiv preprint: v1, 22 February 2025, the only version.
- This is a different work from the Adler et al. position paper, [[Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online]]. It builds on that paper (its ref. [24]) and takes its definition of personhood credentials (PHCs) from it.
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole main text: competitive analysis, methods, demographics table, results, design themes, discussion, limitations and ethics. Every quote was checked. The interview materials at the anonymous.4open.science link were not opened.

**Who is behind it.**
- Ayae Ide and Tanusree Sharma (Pennsylvania State University), working in usable security.
- The study was IRB-approved.
- No funding, acknowledgements or competing-interest statement appears.
- The authors' proposal for blockchain-based multi-issuer issuance (smart contracts, Hyperledger Fabric, Polkadot or Cosmos) is their own design idea (§9.2). The interviews did not test it.

## Facts

- Sample: "semi-structured interviews with 23 participants from the US, and the EU/UK in October 2024" (§5). Recruitment was through social media, CloudResearch and Prolific; each person was paid a $30 gift card for an interview of about 90 minutes (§5.1). The counts do not add up:
  - §5.2 says "10 from the US and 12 from the EU/UK", which totals 22;
  - Table 4 lists one participant living in New Zealand, outside the stated eligibility.
  ^f1
- Skewed sample: "87% of participants holding a Bachelor’s degree and 65% holding a graduate degree", and "65% of participants had a technology background" (§5.2). The authors list limited diversity in education and age as a limitation (§9.3). ^f2
- No working system: participants watched "an introduction video on PHC" made by the authors from Adler et al. Correct answers to "What is the primary goal of PHC?" rose "from 85% to 100%" (§5.3). The authors note that answers might differ with a hands-on prototype (§9.3). ^f3
- Issuers: "Participants expressed varied levels of acceptance regarding the preferred issuers of PHC issuers". Government was the most trusted issuer overall, followed by nonprofits. Some participants accepted private companies for social media and LLM apps (§7.3, Figure 4b). This describes 23 people, not a population. ^f4
- The authors claim novelty: "To our knowledge, this is the first user study to focus on PHCs" (§10). ^f5

## Views

- **Ide and Sharma: design recommendations** drawn from the interviews and sketch sessions (§9.2):
  - tiered verification by sensitivity, from email or phone up to combined biometrics, social graph and physical ID;
  - portable, interoperable verifiable credentials;
  - periodic or random biometric re-verification against credential sharing and theft;
  - decentralised multi-issuer standards.

  These are hypotheses for usable design. They are untested for security or uptake. ^v1
- **The authors: a chicken-and-egg problem holds back adoption.** "the absence of a broad ecosystem of PHC issuers hinders the adoption of systems that rely on PHCs, and conversely, the lack of such systems makes it difficult to incentivize the establishment of PHC issuers" (§9.1). ^v2
