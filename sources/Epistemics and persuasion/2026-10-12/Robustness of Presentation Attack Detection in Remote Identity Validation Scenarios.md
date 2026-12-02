---
type: source
kind: paper
title: "Robustness of Presentation Attack Detection in Remote Identity Validation Scenarios"
author: ["Howard, John J.", "Plesh, Richard O.", "Sirotin, Yevgeniy B.", "Tipton, Jerry L.", "Vemury, Arun R."]
issued: 2026-01-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2602.00109"
arxiv: "2602.00109"
accessed: 2026-10-12
license: "CC BY-SA 4.0 (arXiv HTML)"
tier: 2
areas: ["Epistemics and persuasion", "AI policy and governance"]
topics: ["Remote identity proofing and biometric injection resistance"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Robustness of Presentation Attack Detection in Remote Identity Validation Scenarios

**Provenance.**
- An arXiv preprint (v1, 26 January 2026). The arXiv comment reads "Accepted to the IEEE/CVF WACV 2026 Workshop on Generative, Adversarial and Presentation Attacks in Biometrics (GAPBio)". The workshop version was not located or checked.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv abstract page and the whole v1 HTML (§§1–7 and Tables 1–4) with `fetch-source`. It checked all five of the draft's quoted facts, and all held.
- Figures 2 and 3 (sample counts per scenario, and volunteer demographics) are images and were not read.
- Lowered from tier 1 to 2: an 8-page workshop paper on one facet (bona fide rejection) of liveness checking.
- Licence CC BY-SA 4.0, so adaptations must carry the same licence.

**Who is behind it.**
- Four authors are at the SAIC Identity and Data Sciences Laboratory. Arun Vemury is at the US Department of Homeland Security's Science and Technology Directorate (DHS S&T).
- Funding: "This research was sponsored by the United States Department of Homeland Security’s Science and Technology Directorate on contract number 70RSAT23CB00000003." The data collection was performed by SAIC staff "for the DHS S&T Biometric and Identity Technology Center" (Acknowledgments).
- The same five authors wrote DHS's earlier Remote Identity Validation Technology Demonstration (RIVTD) framework, which the paper cites for its 3% benchmark ([10], §3.4). They advocate scenario testing, which is their own method.
- They evaluate other firms' products, not their own. Vendors are anonymised A–I. No competing-interest statement was seen.

## Facts

- **Design.** "A total of 634 paid volunteers participated in the test in September of 2024" (§3.1). Every volunteer did the auto-capture scenario, and "approximately half of the group participated in two controlled lighting capture scenarios" (§3.1). Each volunteer captured on an iPhone 14, a Pixel 7 and a Galaxy S22 (§3.1). The nine passive PAD subsystems were "each from a different commercial vendor", and all but one had active deployments as of 2024 (§3.3). Original data. ^f1
- **Only legitimate users were tested.** "The focus of this study is the facilitation performance of commercial passive PAD systems" (§3.4). There were no attack presentations, so the paper says nothing about how often attacks get through. ^f2
- **Metric.** Vendors configured their systems "to target a 1% BPCER" (bona fide presentation classification error rate), and "Under a failure is suspicious policy, system non-responses contributed to BPCER" (§3.4). Each system is scored by its worst phone (BPCER max) against a 3% benchmark taken from the DHS RIVTD convention (§3.4). ^f3
- **Results.** The share of systems meeting the 3% benchmark was 0.11 in low light, 0.78 in office light and 0.44 in auto-capture (Table 2, "Met Benchmark"). "PAD G met the 3% BPCER benchmark across all smartphones and scenarios" (§4). Two systems (B and F) failed even in office light. The worst values were C at 0.66 in low light and B at 0.44 in office light (Table 2). ^f4
- **Model.** In a binomial mixed model, "low-light increases the odds of an error by about four-fold relative to office-light" and "the auto-capture workflow roughly doubles those odds" (both p < 0.001; §4). The coefficients 1.40 and 0.70 are log-odds ratios (§3.5, Table 4). At the grand-mean office-light BPCER of 1.4%, the predicted BPCER is 2.8% under auto-capture and 5.4% in low light (§4, Table 4). "The model implies that there is almost as much variation in performance across smartphones as there is across vendors" (§4). ^f5
- **Auto-capture changed more than automation.** Its lighting was 600–650 lux "with a warmer color temperature of 3200K-3350K and a more frontal lighting direction relative to the office-light controlled captures" (§3.2). Face cropping also differed between Apple Vision SDK and Google ML Kit (§3.2, Figure 1). Staff guidance and manual review were absent. ^f6

## Views

- **The authors: lab tests flatter PAD.** "While evaluations conducted in ideal lighting conditions and with manually collected imagery provide valuable benchmarks, they may overestimate real-world PAD performance" (§5). Their reasoning is that users verify alone, at night or in poor light, through auto-capture pipelines that are "rarely included during system testing" (§5). ^v1
- **The authors: fragile PAD erodes security.** Because legitimate users dominate traffic, "system owners may feel pressured to reconfigure systems to facilitate users of RIV systems at the expense of detecting presentation attacks" (§5). They conclude that selecting robust PAD systems, verified by independent evaluation, is crucial (§5). ^v2
- **The authors: phone variety is under-tested.** "the smartphone model used for RIV can be among thousands of different potential options" with distinct cameras and pipelines, and they call for research on hardware effects (§5). ^v3

## Summary

Remote identity checks usually combine document validation, selfie-to-document matching and a liveness (presentation attack detection, PAD) check. This DHS-sponsored scenario test asks how often nine commercial passive PAD systems wrongly reject real people, and how that changes with capture conditions. Each of 634 volunteers was photographed on three phones. All took part in an automated "selfie" flow, and about half also took part in staff-guided captures in office light and in near-darkness.

Under guided office light, seven of nine systems kept their worst-phone false rejection below 3%. In low light only one did, and in auto-capture four did. Only system G passed everywhere. A mixed model puts low light at about four times the odds of a false rejection and auto-capture at about twice. Phone model mattered almost as much as vendor choice.

This bears on the access cost of liveness-gated enrolment, such as personhood credentials bootstrapped from remote ID proofing. Laboratory rejection rates under good light understate what users at home will meet. The authors also argue that this pressure pushes operators to loosen thresholds, which weakens attack detection, although the study did not measure attacks. The auto-capture scenario differs from office light in colour temperature, lighting direction, cropping and the absence of staff, so its effect is not purely "automation". Compare the full-rally results in [[Results for 2025 Remote Identity Validation Rally Presentation Attack Detection Track]] and the end-to-end field study [[A large-scale study of performance and equity of commercial remote identity verification technologies across demographics]].

## Key numbers

- 634 volunteers, September 2024; 9 vendors; 3 phones; 3 scenarios (§§3.1–3.3).
- Lighting: office 600–650 lux at 6100K–6250K; low light 0–20 lux; auto-capture 600–650 lux at 3200K–3350K (§3.2).
- Share of systems meeting the 3% BPCER max benchmark: 11% in low light, 78% in office light, 44% in auto-capture (Table 2).
- Pooled BPCER, mean (median): 0.14 (0.04) in low light, 0.04 (0.00) in office light, 0.08 (0.02) in auto-capture (Table 1).
- Model log-odds: β low 1.40 and β auto 0.70, both p < 0.001. The baseline of 1.4% becomes 5.4% in low light and 2.8% in auto-capture (Table 4).
- One standard deviation of vendor effect spans a BPCER of 0.30%–6.30%; one SD of phone effect spans 0.50%–3.9% (§4).

## Methods and limits

- **Facilitation only.** No attacks were presented, so the results say nothing about security.
- **Paid volunteers at a test facility.** The demographic breakdown is in image-only figures that were not read.
- **Unequal coverage.** All volunteers did auto-capture, but only about half did the lighting scenarios (§3.1).
- **Confounded scenarios.** See f6: auto-capture differs from office light in several ways at once.
- **Model structure.** The model has random intercepts for subsystem and for phone within subsystem, and none for volunteer, although the same volunteers contribute images across phones, scenarios and vendors (§3.5). The authors do not discuss this.
- **Worst-phone metric.** BPCER max is the maximum over three phones, not a bound over the phone market. Thresholds were set by the vendors beforehand.
- **Rates only.** Per-cell error counts are not tabulated (Tables 2–3 give rates). Vendors are anonymous.
