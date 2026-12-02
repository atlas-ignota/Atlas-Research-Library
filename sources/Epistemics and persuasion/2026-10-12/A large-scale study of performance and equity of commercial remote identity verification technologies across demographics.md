---
type: source
kind: paper
title: "A large-scale study of performance and equity of commercial remote identity verification technologies across demographics"
author: ["Fatima, Kaniz", "Schuckers, Michael", "Cruz-Ortiz, Gerardo", "Hou, Daqing", "Purnapatra, Sandip", "Andrews, Tiffany", "Neupane, Ambuj", "Marshall, Brandeis", "Schuckers, Stephanie"]
issued: 2024-09-18
publisher: "arXiv"
link: "http://arxiv.org/abs/2409.12318"
arxiv: "2409.12318"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv HTML)"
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

# A large-scale study of performance and equity of commercial remote identity verification technologies across demographics

**Provenance.**
- An arXiv preprint (v1, 18 September 2024), with no arXiv comment. Howard et al. (2026) cite it as published in the 2024 IEEE International Joint Conference on Biometrics (IJCB), pp. 1–8 ([[Robustness of Presentation Attack Detection in Remote Identity Validation Scenarios]], ref. [8]). That proceedings version was not checked.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv abstract page and the whole v1 HTML (§§1–9, including Table 1 and the acknowledgments) with `fetch-source`. It checked all four of the draft's quoted facts, and all held.
- Figures 3 and 4 (the per-demographic false negative rate tables and plots) are images and were not read, so the subgroup values themselves are not in this note.
- Lowered from tier 1 to 2.

**Who is behind it.**
- The listed affiliations are Clarkson University (Fatima, Hou, Purnapatra, Stephanie Schuckers), the University of North Carolina Charlotte (Michael Schuckers), the US General Services Administration (GSA) and DataedX Group LLC.
- GSA recruited the participants and procured the products. The authors "partnered with" GSA to explore whether remote identity proofing "could create unforeseen barriers to accessing government services and benefits for some demographic groups" (§2).
- Funding: "This work was supported by grants from the US National Science Foundation CNS-1650503 and CNS-1919554, and the Center for Identification Technology Research (CITeR)" (§9). No competing-interest statement was seen.
- Stephanie Schuckers is also the editor of FIDO's face-verification certification requirements and an editor of FIDO's document-authenticity requirements. FIDO acknowledges Michael Schuckers for statistics advice. See [[FIDO Biometrics Requirements - Version 5.0 Review Draft]] and [[Document Authenticity Verification Requirements]]. The same people are therefore shaping both the evaluation methods and the certification rules.

## Facts

- **Design.** GSA recruited "3,991 participants who completed the full set of checks", between August 2023 and April 2024, through grassroots recruitment, social media and survey panels. Participants who abandoned the study partway "were not included in the results presented here" (§4). ^f1
- **Procedure.** Each participant photographed their own ID and a selfie on their own phone for "five randomly-ordered vendors" (§4). "Participants are not made aware of RIdV software successes or failures" (§4). ^f2
- **Vendors.** GSA procured 11 products. Five were "selected due to timelines and compatibility" with the study platform and anonymised as Dingo, Hedgehog, Wombat, Marmot and Badger (§4). Original data. ^f3
- **End-to-end error.** The metric is the false negative rate (FNR) for genuine users, and "A rejection could be due to any component in the software (capture, PAD, matcher, etc)" (§2). Mean FNR ± margin by vendor: Marmot 10.5% ± 4.5%, Wombat 14.6% ± 4.9%, Badger 14.3% ± 7.9%, Dingo 15.8% ± 5.5% and Hedgehog 53.1% ± 8.2% (§6). "Overall the error rate for even the best solution was over 10%" (§7). ^f4
- **Equity findings.**
  - Dingo's error rate was above the band for Black/African American participants and for the darkest skin-tone group (Monk 7/8/9/10).
  - Wombat's was below the band (more favourable) for Asian American and Pacific Islander participants.
  - Marmot was within the band for every group (§6).
  - The authors add that, "while not significant, several other vendors (Hedgehog, Wombat, Badger) had FNR that was close to the upper bound for Monk7/8/9/10" (§7). ^f5
- **Fraud excluded.** "The results presented here do not include performance for fraud detection" (§7). Known fraudulent transactions were inserted "to ensure that the provided vendor solution was not tuned toward legitimate users", but they are not reported (§7). ^f6
- **Equity test.** A group is inequitable if its FNR "falls outside statistical error bounds generated assuming equality of FNR across all demographics" (§3). One margin M per vendor is set by bootstrapping the maximum deviation across all demographic categories (B = 1000, α = 0.05; §5). The authors note that a smaller group "leads to an increase in the variability, which in turn causes the bounds to be wider"; Monk 7/8/9/10 had 576 people (§7). ^f7

## Views

- **The authors: a band-based fairness test.** Groups within the bounds "are considered fair", while those exceeding them are not (§7). They conclude that "it is necessary to evaluate products across demographic groups" (Abstract). ^v1
- **The authors: judge errors against the alternatives.** A 10%+ error rate "must be considered in the context of the alternatives for remote identity verification". In-person enrolment is less convenient, and checks based only on name, birth date and social security number are more fraud-prone. Checking against authoritative sources such as DMV records could improve performance (§7). ^v2
- **The authors: the errors are probably understated.** Dropping non-completers "may be an underestimate of the errors for a specific vendor as subjects who dropped out may be less comfortable with the technology" (§7). ^v3

## Summary

Most fairness studies of face recognition test a matching algorithm on a fixed image set. This study, run with the US General Services Administration, tested five commercial remote identity verification products end to end. Real people used their own phones, in their own surroundings, to photograph their ID and take a selfie. A rejection from any stage (capture, document check, liveness or face match) counted as an error.

Among 3,991 people who completed all five products, even the best product rejected 10.5% of genuine users, and the worst rejected 53.1%. Using a bootstrap band around each product's overall rate, the authors found one product with higher rejection for Black/African American participants and for the darkest skin tones, and one with lower rejection for Asian American and Pacific Islander participants. The best product was within the band for all groups.

This is the clearest field estimate in the library of how many legitimate people fail remote ID proofing on a first pass. That number limits any personhood credential or "verified human" scheme that relies on commercial remote ID verification. Two caveats about the design matter:
- The population excludes people who gave up partway, which the authors say probably understates errors.
- Being "within the band" is a failure to detect a difference, not a demonstrated equivalence. The band widens for smaller groups (the authors note this for the darkest skin-tone group).

Fraud resistance was not reported. The DHS rally reports test the separate components in controlled conditions: [[Results for 2025 Remote Identity Validation Rally Selfie Match to Document Track]], [[Results for the 2025 Remote Identity Validation Rally Identity Document Validation Track]] and [[Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track]].

## Key numbers

- 3,991 completers; recruitment from August 2023 to April 2024; 5 of 11 procured products tested (§4).
- Bootstrap 95% margins M: Dingo 0.0547, Hedgehog 0.0821, Wombat 0.0493, Badger 0.0788, Marmot 0.0448 (Table 1).
- FNR: Marmot 10.5%, Badger 14.3%, Wombat 14.6%, Dingo 15.8%, Hedgehog 53.1% (§6).
- Monk 7/8/9/10 skin-tone group: 576 people (§7).

## Methods and limits

- **Who was counted.** Complete-case analysis that excludes dropouts (§4, §7). Recruitment was not random, and the products were picked for compatibility.
- **What the test can show.** The equity test detects departures from a common band. It is not an equivalence test with a pre-set acceptable gap, and a single margin per vendor is driven by the noisiest category (§5).
- **No breakdown by cause.** Failures are not split by stage (capture, document, liveness, match); the authors list this as future work (§7).
- **Snapshot.** Products were tested as of 2023–24. Vendors are anonymous. Skin tone was self-reported on the Monk scale.
- **Text slips.** Hedgehog's stated bounds "(44.9%, 63.1%)" do not equal 53.1% ± 8.2%, which gives 44.9%–61.3% (§6). The worked example in §5 prints Dingo's interval with its bounds reversed.
