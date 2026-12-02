---
type: source
kind: standard
title: "Digital Identity Guidelines: Identity Proofing and Enrollment (NIST SP 800-63A-4)"
author: ["Temoshok, David", "Abruzzi, Christine", "Choong, Yee-Yin", "Fenton, James L", "Galluzzo, Ryan", "LaSalle, Connie", "Lefkovitz, Naomi", "Regenscheid, Andrew", "Vachino, Maria", "National Institute of Standards and Technology"]
issued: 2025-08-01
publisher: "National Institute of Standards and Technology (U.S.)"
link: "http://dx.doi.org/10.6028/NIST.SP.800-63a-4"
doi: "10.6028/nist.sp.800-63a-4"
report-number: "NIST SP 800-63A-4"
accessed: 2026-10-14
license: "Not subject to copyright in the United States (stated in the publication)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Personhood credentials and remote identity verification","Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Digital Identity Guidelines: Identity Proofing and Enrollment (NIST SP 800-63A-4)

**Provenance.**
- **Edition and dates.**
  - The final NIST Special Publication, dated July 2025 on the cover. It was approved by the NIST Editorial Review Board on 2025-05-30 and supersedes SP 800-63A (2017, updated 2020).
  - `bib` gives 2025-08-01, which is used here. The dot's 2025-07-31 came from the CSRC page.
  - It is one volume of the SP 800-63-4 suite. The companion volumes on authentication (800-63B-4) and federation (800-63C-4) were not read.
- **What was read.** The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the NIST PDF with `fetch-source`:
  - front matter and contents;
  - §1 (Introduction, expected outcomes, IALs);
  - §3.11 biometrics, §3.14 injection and forged media, §3.15 exception handling and trusted referees;
  - the §4.2 introduction and pathway recording;
  - §5.1 subscriber accounts.
- The full IAL requirement sections (§4) were not reviewed.
- **Checks.**
  - All six of the dot's quotes are verbatim.
  - The dot's detail about the digital-evidence pathway was removed as not checked closely.
  - Its "Library inference" was also removed.
- Lowered from tier 1 to 2.

**Who is behind it.**
- Most authors are NIST staff in the Applied Cybersecurity, Information Access and Computer Security divisions. Naomi Lefkovitz is a former NIST employee who did the work while at NIST.
- Three co-authors are external: Christine Abruzzi (Cacapon Cyber Solutions), James L. Fenton (Altmode Networks) and Maria Vachino (Calvert Consulting LLC).
- It was written under NIST's FISMA responsibilities for federal systems. Other organizations may use it "on a voluntary basis".
- It is a requirements document. It contains no performance data on real providers.

## Facts

- **Uniqueness is only local.**
  - Identity resolution means that "the claimed identity corresponds to a single, unique individual within the context of the population of users served by the CSP or online service" (§1.1).
  - §5.1 requires "a unique subscriber account for each active subscriber in its identity system".
  - Nothing in the parts read requires uniqueness across providers.
  ^f1
- **Assurance levels.**
  - "No identity proofing" is a level of its own.
  - IAL1 "provides some assurance that the applicant is associated with that identity" and "is designed to limit highly scalable attacks (e.g., automated enrollment attacks)".
  - IAL2 adds evidence and stronger verification.
  - IAL3 requires an on-site attended session with a proofing agent and at least one biometric (§1.2).
  - CSPs "may enroll and establish a subscriber account for applicants who have not been identity-proofed (e.g., pseudonymous accounts)" (§5.1).
  ^f2
- **Three routes to IAL2.**
  - §4.2 "presents three different pathways": Non-Biometric, Biometric and Digital Evidence.
  - CSPs offering several pathways "SHALL record in the subscriber record which pathways were followed" and make this available to relying parties (§4.2.6).
  ^f3
- **Biometric thresholds.**
  - For 1:1 verification: "False match rate: 1:10,000 or better" and "False non-match rate: 1:100 or better".
  - 1:N deduplication is optional: CSPs "MAY use one-to-many (1:N) identification in support of resolution or deduplication". If they do, the false positive identification rate must be 1:1,000 or better, tested on a gallery of at least 90% of operational size. No enrollment may be declined without manual review.
  - Demographic performance may be no more than 25% worse than overall.
  - Remote presentation-attack detection must meet IAPAR < 0.07.
  - All from §3.11.
  ^f4
- **Deepfakes and injection.**
  - "Many emerging attacks on both attended and unattended remote identity proofing processes pair digital injection attacks with increasingly effective and available generative AI tools".
  - "A biometric comparison performed with a captured sample does not prevent these attacks". Liveness and presentation-attack detection help, but "even these mechanisms are not sufficient to address all possible cases" (§3.14).
  - Required controls include detecting virtual cameras and emulators and analysing all media for manipulation (§3.14).
  ^f5
- **Exceptions and inclusion.**
  - CSPs must document exception handling. "These documented processes SHOULD include providing trusted referees to support applicants who are otherwise unable to meet the requirements of IALs 1 and 2" (§3.15).
  - Examples include people who "do not possess and cannot obtain the required identity evidence" (§3.15.1).
  - Each trusted-referee session must be recorded with its reasons and decision (§3.15.1, item 4). Its use is recorded in the subscriber account (§5.1).
  ^f6

## Views

- **NIST: privacy and usability are part of proofing.** "Identity proofing services are expected to incorporate privacy-enhancing principles (e.g., data minimization) and employ good usability practices" (§1.1). ^v1
- **NIST: trusted referees as the inclusion path.** Trusted referees "offer a critical path for those who are unable to complete identity proofing by other means" (§3.15.2). ^v2
- **NIST: generative AI is the emerging attack surface.** The guideline frames injected deepfakes as a current threat to all remote proofing. It responds with layered controls and testing, and claims no perfect defence (§3.14). ^v3

## Summary

SP 800-63A-4 is the US federal standard for identity proofing: establishing that an online applicant is a specific real person, to a stated identity assurance level (IAL). It breaks proofing into resolution (which person in the provider's population), validation of evidence and attributes, and verification that the applicant owns the evidence. On top of that come enrollment and fraud management.

IAL1 aims at scaled automated attacks. IAL2 adds stronger evidence and three verification pathways, including non-biometric and digital-credential routes. IAL3 requires in-person attended proofing with a biometric.

The 2025 revision adds:
- explicit requirements against injected and AI-forged media;
- detailed biometric performance and demographic-parity thresholds;
- mandatory exception handling, with trusted referees and applicant references for people who lack documents.

For personhood-credential debates, the key point is scope. Uniqueness is defined within one provider's user population. Deduplication against a biometric gallery is optional, so an IAL designation does not imply that a person holds only one credential across providers. The thresholds are conformance requirements, not measured performance of deployed providers. NIST itself says injection attacks cannot be fully prevented by today's mechanisms.

The standard therefore pairs naturally with:
- [[Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online]], which accepts one credential per person per issuer;
- [[Verifiable Credentials Data Model v2.0]], which leaves issuer trust out of scope;
- [[What are World ID Proofs and how do I use them in World ID app]], where only one proof type claims uniqueness.

## Key numbers

- 1:1 biometric verification: FMR 1:10,000 or better; FNMR 1:100 or better (§3.11).
- 1:N identification (optional): FPIR 1:1,000 or better; test gallery at least 90% of operational size (§3.11).
- Demographic differential: no more than 25% worse than overall (§3.11).
- Presentation attack detection: IAPAR < 0.07 (§3.11).
- Three IALs plus "no identity proofing" (§1.2); three IAL2 pathways (§4.2).

## Methods and limits

- **Requirements, not results.** It specifies what conforming providers must do. It does not show that any provider meets it, or what error rates hold in practice.
- **Federal and local scope.** It is written for US federal services. Uniqueness is defined only within a provider's own population.
- **Partial read.** Only selected sections of this volume were read. The authentication and federation volumes, which govern later account use, were not.

## IAL2 routes and mandatory-gateway exclusion — codex-1, 2026-10-14

**Provenance of addition.** A reading agent read the current [official HTML](https://pages.nist.gov/800-63-4/sp800-63a.html), §§3.15, 4.2 and 6; this writer checked §§4.2.2–4.2.6.2 and the exception/minor requirements in the downloaded helper text. This extends the earlier partial reading; other IAL requirements and companion volumes remain outside this addition. The prescribed bib helper was rerun on the DOI: authors, issue date, publisher and identifier match the prior verification and retracted remains false. It returns the generic title “Digital identity guidelines :”; the existing descriptive title retains the volume identity stated on the primary publication.

### Additional Facts

- Ordinary IAL2 core attributes require "at least one government identifier" (§4.2.3); acceptable evidence combinations are one FAIR plus one STRONG, two STRONG, or one SUPERIOR (§4.2.2). As of the 2025 final standard; original normative requirements, not observed applicant success. Exception processes are separately specified. ^f7
- The non-biometric pathway permits confirmation at a "physical address (i.e., postal address)" (§4.2.6.1), obtained from the evidence and validated with an authoritative source. It avoids automated biometric comparison, but can still use manual comparison to a facial image; remote/unattended types verify ownership of every evidence piece, while onsite attended verifies the strongest. As of 2025; original permitted pathways, not proof that all providers offer them. ^f8
- Providers "SHOULD deploy more than one pathway" (§4.2.6); digital-evidence routes can use validated accounts, qualifying authentication/federation or cryptographically signed evidence (§4.2.6.2). As of 2025; original recommendation/requirements. Therefore conformance does not mean every applicant must have a smartphone, bank account or automated selfie check. ^f9
- General reference provision is conditional, while providers serving under-18s "SHALL support the use of applicant references" (§§3.15.3–3.15.4). The standard separately lists people without evidence, disabled/older/homeless users, limited-device users, unbanked/thin-credit users, identity-theft victims and disaster-displaced users as potential trusted-referee users (§3.15.1). As of 2025; original inclusion design, without measured exclusion prevalence. ^f10

**Assessment, this lane's inference.** Mandatory accountability does not itself dictate one government-document/selfie/bank route. Assurance level, route availability, relying-party acceptance and recovery need separate choices and measurements. [[Inclusion monitoring report 2026 - UK identity verification]] measures sparse alternative-route offerings; [[National Taxpayer Advocate 2025 report - Identity barriers for taxpayers abroad]] supplies a deployment example. The latter's rates cannot be predicted from this standard's conformance thresholds.
