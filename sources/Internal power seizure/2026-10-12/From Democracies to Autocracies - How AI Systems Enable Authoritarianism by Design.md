---
type: source
kind: paper
title: "From Democracies to Autocracies: How AI Systems Enable Authoritarianism by Design"
author: ["Sania, Jeba", "Ziosi, Marta", "Barez, Fazl"]
issued: 2026-06-15
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.17286"
arxiv: "2606.17286"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Internal power seizure", "AI policy and governance"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# From Democracies to Autocracies: How AI Systems Enable Authoritarianism by Design

**Provenance.**
- An arXiv preprint, v1 posted 15 June 2026 (cs.CY). The PDF header reads "Preprint, 2026, Online" and names no venue. No other version was found.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv abstract page and the full v1 PDF text (§§1–9) with `fetch-source`. The appendix tables (Tables 2–3) did not come through in the extracted text and were not checked. All 24 quotes in this note were checked verbatim; the dot's five facts held. The dot's own inferences were removed.

**Who is behind it.**
- Jeba Sania (Harvard Kennedy School), Marta Ziosi and Fazl Barez (University of Oxford).
- Funding: "supported by the authors’ affiliation with the Oxford Martin AI Governance Initiative, funded by the Berkeley Existential Risk Initiative" (Acknowledgements). The acknowledgements also thank Keir Reid, Isaac Friend and Igor Krawczuk, co-authors with Barez of [[Toward Resisting AI-Enabled Authoritarianism]]. That paper's framework is used to classify the systems studied here (§4.2).
- The paper discloses AI use: Grammarly, ChatGPT and Claude were used for grammar, tables and fluency, and "No generative AI was used to develop the core ideas or structure of the paper" (§8).
- Stance: explicitly concerned with AI-enabled authoritarianism in democracies as well as autocracies. The case evidence is secondary and leans heavily on investigative journalism and NGO reports, for example +972 Magazine on Lavender and Human Rights Watch and ASPI on Xinjiang.

## Facts

- **Cases and selection.** Six systems: FlockSafety ALPR (US), live facial recognition vans (UK), SlimmeCheck (Amsterdam welfare fraud), Lavender (Israel, Gaza), IJOP (Xinjiang) and Sfera (Moscow Metro). They were chosen on evidence of AI, system type, regime variation and "availability of public system documentation" (§1). Documentation had to be "in the English language (the working language of the author)" (§4.2, Deployment Data Availability). ^f1
- **What "systematic" means.** Each case was coded against the same ten lifecycle dimensions, from ideation to current state. The authors say "systematic" here means this, "rather than a specific review protocol" (§4.1, footnote 1). ^f2
- **Evidence window.** Most sources were examined "from July to August 2025" (§4.3), about ten months before the preprint was posted. ^f3
- **One-sided by design.** The study looks for enabling features "before evaluating the countervailing features that might mitigate authoritarian outcomes", which it leaves for future work (§4.3). ^f4
- **Hypothesis not borne out.** "We hypothesize that these factors will vary significantly between the liberal democratic, authoritarian, and hybrid regimes" (§3). The results instead find patterns across systems regardless of regime, "suggesting regime classification does not fully account for the presence of enabling features" (§5). ^f5
- **Case details the paper repeats from secondary sources.**
  - Lavender: "a 10% identification error margin" (§5.1.1). Investigators reported analysts "spending only 20 seconds to verify whether identified targets were males" (§5.1.3). Both repeat Yuval Abraham's 2024 reporting in +972 Magazine and on Democracy Now.
  - Flock ALPR: cameras "in over 6,000 cities" (§5.1.1; cites FlockSafety's own "National LPR Network" product page).
  - Sfera: "as of 2022, 141 Moscow residents identified through Sfera were effectively detained for participation in protests" (§5.1.4; repeats OVD-Info, "Repressions in Russia in 2022", not read).
  - IJOP: "simple rules-based logic is used to determine detentions" rather than ML predictions (§5.1.5; repeats investigative reports).
  ^f6
- **Outcomes.** "only SlimmeCheck was formally dismantled by city officials after a series of bias audits" (§5.2). Amsterdam officials cited evaluation data showing it "performed worse than the existing analogue system" (§6.2). Lavender is reported but not confirmed to be out of use. The other systems are expanding (§5.2). ^f7
- **Information gaps.** Except for SlimmeCheck, "there is limited or incomplete information regarding model specifications, training data, and the technical stack each system is embedded in" (§5.2). Only SlimmeCheck and the UK LFR vans had third-party evaluations (§5.2). ^f8
- **Authors' caveat.** With six cases, "these findings cannot be widely generalized across all contexts and AI deployments" (§6.4). ^f9

## Views

- **Sania, Ziosi and Barez: fragmentation is an under-studied route.** Fragmented, privately run deployments such as Flock diffuse accountability, and so "fragmented systems represent an underscrutinized mode of authoritarian risk" (§1, §5.2). Their evidence for this is a single case. ^v1
- **The authors: this is a present risk, not a future one.** Enabling features do not depend on highly capable models, and AI-enabled authoritarianism "can occur without the development of artificial general intelligence" (§6). ^v2
- **The authors' recommendations.**
  - Developers "should assume that government and public infrastructure systems may be repurposed after deployment" and should build in technical safeguards (§6.1).
  - Policymakers should require transparency and set red lines before pilots: "Establishing performance red lines before systems are piloted is crucial" (§6.2).
  - Policymakers should also "enforce strict data-sharing regulations between agencies with explicit data retention limits" (§6.2).
  - The authors concede these measures cannot eliminate the risk (§6).
  ^v3

## Summary

The paper argues that AI-enabled authoritarian practices are not confined to autocracies. It builds a six-part framework of authoritarian characteristics from the comparative-politics literature: coercive capacity, accountability erosion, symbolic safeguards, information control, anticipatory repression and boundary control. It then maps six deployed AI systems in six countries across ten lifecycle stages, from ideation and procurement through testing, rollout, oversight and current state.

It finds the same enabling features in liberal democracies and autocracies, in different combinations:
- data integration and the co-optation of administrative systems (Sfera, IJOP, Flock);
- regulatory gaps and law-enforcement exemptions (Russia's biometric law, UK facial recognition);
- weak user compliance that turns human oversight into a formality (Lavender's 20-second checks, vague Flock search logs);
- encoding of protected group traits (Uyghur detection, SlimmeCheck's nationality bias).

Centralized systems escape oversight because executives control them. Fragmented systems escape it because responsibility is spread across vendors, police and private customers. The authors conclude that the risk comes from design and deployment choices throughout the lifecycle, not from frontier capability. They recommend misuse-resistant design, pre-pilot performance red lines, transparency mandates and data-sharing limits.

This is a useful map of the mechanisms by which state AI use concentrates power, and it supports the claim that the risk exists in democracies now. It is not evidence of how much AI adds beyond pre-existing surveillance institutions. The cases were selected because they are controversial and documented, the coding looks only for enabling features, and much of the evidence is investigative journalism. In one case, IJOP, the paper itself reports that detention decisions used simple rules rather than ML.

## Key numbers

- 6 systems in 6 countries, coded on 10 lifecycle dimensions against 6 authoritarian characteristics (§1, §2.1.6, §4.1).
- Most sources examined July to August 2025 (§4.3).
- Lavender: 10% identification error margin and about 20 seconds of analyst review per target, from +972 Magazine reporting (§5.1.1, §5.1.3).
- Flock ALPR: over 6,000 cities (§5.1.1).
- Sfera: 141 Moscow residents identified and detained over protests, as of 2022 (§5.1.4).
- 1 of 6 systems (SlimmeCheck) formally dismantled (§5.2).

## Methods and limits

- **Qualitative, unsystematic case selection.** Cases were chosen by English-language documentation availability and controversy. There is no sampling frame and no comparison with systems that did not enable these practices.
- **Asymmetric coding.** Only enabling features were coded. Countervailing features were deferred (§4.3), so the design cannot weigh net effects.
- **Secondary evidence.** Much of the evidence is investigative reporting and NGO material. The authors excluded opinion blogs and unverified social posts (§4.3), but the underlying allegations were not independently checked here.
- **Uneven information.** Technical details are thin for most systems (§5.2). The authors read these gaps as themselves reflecting differences in oversight (§6.2).
- **Heterogeneous units.** The systems differ greatly in scale and purpose. The authors acknowledge limits to comparability (§6.4).
- **Appendix not checked.** Appendix Tables 2–3 (selection criteria per system; feature mapping) were not seen in the extracted text.
