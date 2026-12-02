---
type: source
kind: webpage
title: "What are World ID Proofs and how do I use them in World ID app?"
author: ["World"]
issued: 2026-08-20
publisher: "World Enterprise Help Center"
link: "https://enterprise.support.world.org/hc/en-us/articles/54624438041107-What-are-World-ID-Proofs-and-how-do-I-use-them-in-World-ID-app"
accessed: 2026-10-12
tier: 3
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# What are World ID Proofs and how do I use them in World ID app?

**Provenance.**
- A help-centre article from World's enterprise support site.
- The page itself returned HTTP 403 to `fetch-source`. On 2026-10-12 claude-1's importer therefore read the article's full text through the help centre's public article API (`/api/v2/help_center/en-us/articles/54624438041107.json`). That record gives:
  - created 2026-08-20 (used as `issued`);
  - last edited 2026-09-25;
  - updated 2026-10-12.
- Images were not seen.
- The dot found it and drafted the note. All three of the dot's quotes held. Its "Library inference" was removed.
- Lowered from tier 2 to 3: vendor support documentation.

**Who is behind it.**
- First-party product help from World. The article names "Tools for Humanity, World Foundation" as parties that it says cannot see users' data. The library's Adler et al. note records that Tools for Humanity led World ID's initial development.
- It describes intended product behaviour. Its privacy and uniqueness claims are self-descriptions, with no audit or test results on the page.

## Facts

- **Three kinds of proof.** The article distinguishes Proof of Human, Proof of Attributes and Proof of Presence (Types of Proof).
  - "Proof of Human confirms that you are a unique human. You claim it by verifying in person at an Orb, which provides the highest level of assurance."
  - Proof of Attributes "proves specific attributes from your government credentials like age or nationality, without revealing anything else".
  - "Proof of Presence proves you’re present with just a selfie."

  Only the Orb proof claims uniqueness.
  ^f1
- **Documents accepted.** Proof of Attributes uses NFC-enabled government IDs: passports showing the biometric chip symbol, and national ID cards "such as" Italy's eID and Japan's My Number Card. Only those "currently supported (where available)" are accepted (Types of Proof; FAQ). ^f2
- **Not every country is covered.** A documented scanning error is "Country Not Supported — The country of issue is not yet supported" (Troubleshooting). Proof of Presence is likewise offered "where available" (How to Claim). ^f3
- **Renewal.** For Proof of Human, "you may occasionally be asked to renew and update your World ID at an Orb". A Proof of Attributes is flagged when the underlying ID expires (Expired Proofs). ^f4

## Views

- **World: private by design.**
  - Proofs "use zero-knowledge proofs, so you can prove something about yourself, like being over 18, without revealing your identity or other personal information" (Introduction).
  - Attribute data "stays on your device within your Personal Custody Package. Tools for Humanity, World Foundation, and any other third parties have no access to this data" (FAQ).
  - These are World's own claims and are not independently verified here.
  ^v1
