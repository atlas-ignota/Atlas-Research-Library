---
type: source
kind: article
title: "A Landscape Survey of Private Digital Credentials"
author: ["Larkin, CJ", "DiResta, Renée"]
issued: 2026-04-30
publisher: "Tech Policy Press"
link: "https://www.techpolicy.press/a-landscape-survey-of-private-digital-credentials/"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Landscape Survey of Private Digital Credentials

**Provenance.**
- An analysis article in Tech Policy Press. It follows the authors' June 2025 survey of national digital ID systems in the same outlet.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole article with `fetch-source`. The linked vendor pages and press reports were not followed.
- All four of the dot's quotes held. Its two critiques (Humanity Protocol bot rate, Yoti "majority") were checked and are recast below as facts about the text. Its unattributed weighting was removed.
- Lowered from tier 2 to 3: a secondary map that relies mostly on company statements and press reports.

**Who is behind it.**
- CJ Larkin is "an MPP student and Tech and Public Policy Scholar at Georgetown University".
- Renée DiResta is "an Associate Research Professor at the McCourt School of Public Policy at Georgetown University" and the author of *Invisible Rulers*.
- Tech Policy Press is "a 501(c)(3) organization". No funding or competing-interest statement accompanies the article.
- The authors frame the field around privacy, legitimacy and redress. Most adoption figures are the companies' own.

## Facts

- **Scope.**
  - Providers were chosen because they "issue a reusable credential or wallet-based identity a user can present repeatedly", position themselves as infrastructure, and represent distinct architectures.
  - "The profiles below are not exhaustive".
  - There are ten profiles in three buckets:
    - decentralized: WorldID, Humanity Protocol, Proof of Humanity, iDen2, BrightID;
    - centralized: ID.me, Yoti, Jumio, Clear;
    - blended: Idemia.
  - The buckets "reflect the dominant trust model, not a pure architecture" (introduction; The technological underpinnings).
  ^f1
- **Adoption figures use different units.** All are company self-reports as relayed by the article:
  - WorldID: "nearly 38 million users, with 17,827,388 verified humans" (end of 2025).
  - ID.me: "over 157 million users", and "70 million people have used ID.me’s wallet" (April 2025).
  - Yoti: 21.5 million wallet downloads.
  - Jumio: "has over processed over 1 billion transactions" (sic).
  - Clear: "more than 25 million people".
  - Proof of Humanity: "over 20,000 humans have registered".

  These units cannot be summed into a count of credentialed people (respective profiles).
  ^f2
- **Humanity Protocol's numbers are disputed.**
  - The company self-reports over 8 million Human IDs.
  - Leaked audio has founder Terence Kwok saying "the number of people who were actually verified I think it’s approaching a million".
  - The authors infer that "nearly 88% of the Humanity Protocol network could be bots". That figure is arithmetic on unverified accounts, not a measured bot rate (Humanity Protocol profile; repeats DL News).
  ^f3
- **An internal inconsistency on Yoti.** The article gives Yoti's wallet downloads as "surpassing 21.5 million by the end of the year (with the majority of downloads coming from users in the UK)". It then says "over 7.3 million digital ID wallet downloads were made in the UK", which is about a third of the total (Yoti profile). ^f4
- **Regulatory pushback on World.**
  - "Colombia ordered an “immediate and permanent closure” of WorldID in the country".
  - Thailand, Kenya and the Philippines have disputed its deletion claims or prohibited rollout.
  - Both points come from the WorldID profile and repeat press reports.
  ^f5
- **Which key signs the example credential.** Its explainer says an over-21 credential is "signed with your private key" and checked against the holder's DID. The issuer's signature is not mentioned (The technological underpinnings). Compare [[Verifiable Credentials Data Model v2.0]] §5.1, where verifiers rely on issuers. ^f6

## Views

- **Larkin and DiResta: zero-knowledge does not remove trust in issuers.** "ZKPs can reduce unnecessary data disclosure, but they don’t erase the need to trust the underlying issuance process—or to have mechanisms for revocation, dispute, and redress when a credential is wrong or compromised" (The technological underpinnings). ^v1
- **The authors: acceptance is the bottleneck for self-sovereign identity.** "A wallet full of credentials is only useful if relying parties like banks, employers, or platforms accept the issuers and their verification processes as legitimate and trustworthy" (same section). ^v2
- **The authors: identity is becoming infrastructure.** "The hardest questions are not purely technical; they’re those that relate to legitimacy, auditability, and appropriate tradeoffs" between fraud, agentic autonomy and privacy (Conclusion). ^v3
