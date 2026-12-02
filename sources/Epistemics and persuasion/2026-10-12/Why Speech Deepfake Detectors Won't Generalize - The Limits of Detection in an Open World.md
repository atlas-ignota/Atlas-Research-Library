---
type: source
kind: paper
title: "Why Speech Deepfake Detectors Won't Generalize: The Limits of Detection in an Open World"
author: ["Berisha, Visar", "Kadambi, Prad", "Lenz, Isabella"]
issued: 2025-09-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2509.20405"
arxiv: "2509.20405"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["Epistemics and persuasion", "Cyber and infrastructure resilience"]
topics: ["Personhood credentials and remote identity verification"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Why Speech Deepfake Detectors Won't Generalize: The Limits of Detection in an Open World

**Provenance.**
- A short arXiv paper (six pages plus references): v1, 23 September 2025, the only version. The PDF is dated "September 2025". No venue is stated.
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the whole PDF and checked every quote.
- The underlying benchmark (Kwok et al., Interspeech 2025) was not read. The results appear only as a plot (Figure 2), so no numerical error rates are given here.

**Who is behind it.**
- The PDF lists Visar Berisha, Prad Kadambi and Isabella Lenz with no affiliations, funding or competing-interest statement.
- An Arizona State University news Q&A of 21 November 2025 (https://news.engineering.asu.edu/2025/11/grounding-media-in-the-human-body-in-the-age-of-ai/, read 2026-10-12) adds context:
  - Berisha is "an associate dean of research and commercialization and professor" in ASU's School of Electrical, Computer and Energy Engineering.
  - Berisha and Lenz developed OriginStory, a radar-and-microphone system that "provides continuous proof-of-personhood".
  - In that Q&A Berisha argues that "AI-based detectors will always carry vulnerabilities that can be exploited".
- So the paper's conclusion (rely less on detectors, more on provenance, liveness checks and personhood credentials) matches the alternative two of its authors are building. The paper does not mention this.
- Kadambi's affiliation was not found.

## Facts

- The data are reused, not new. The paper reanalyses Kwok et al.'s cross-testing results: "three detectors based on semi-supervised learning", "nine bona fide datasets, and more than 160 spoof subsets released between 2019 and 2024" (§2). ^f1
- Focus: the analysis centres on "the strongest detector (Wav2Vec-SCL)". Results are regrouped by:
  - the domain of the genuine speech: nine datasets mapped to six domains, from audiobooks to teleconferencing (Table 1);
  - the year the spoofing system was released (§2).
  ^f2
- Metric: the "equal error rate (EER)", the threshold at which false positives equal false negatives, averaged within each domain and then across the spoof subsets of a year (§2). ^f3
- Results: errors "are comparatively low for legacy spoof families (2019, 2021) and remain modest for 2022, but increase sharply for 2024 across nearly all domains". Conversational settings (teleconferencing, interviews and podcasts, social media) degrade most; read speech is most tractable. "the trend (higher mean EER in 2024) is consistent across all three detectors" (§3). ^f4
- Supporting example: in the ASVspoof 2021 deepfake challenge, the best system's error fell during development but jumped on day 43, when the evaluation set introduced new attacks, codecs and conditions. The figure is taken from the ASVspoof 2021 paper (Figure 3, §4). ^f5

## Views

- **Berisha, Kadambi and Lenz: detectors face "coverage debt".** Devices, environments, codecs, platforms, speaking styles, languages, accents and attack families combine, so "growth is multiplicative while collection is additive" (§1). Beyond missing data, overlap between real and synthetic speech "guarantees a non-zero error floor for any detector" (§4). ^v1
- **The authors: one detector's weakness generalises.** "Because these uncertainties are structural rather than model-specific, we expect our empirical results with Wav2Vec-SCL to generalize". The reasoning is that weaker detectors are unlikely to do better than the best one (§4). This is an argument, not a test of future methods. ^v2
- **The authors: use detectors only as one layer.** Detectors "should not be treated as primary gates for high-stakes decisions" and are "best used as monitoring or triage tools", with domain-specific, recalibrated thresholds (§4.1). They call for a layered defence: "capture-time attestation, personhood credentials, challenge–response protocols, and multi-channel corroboration" (§4.1). ^v3

## Summary

The paper argues that speech deepfake detection cannot keep up in deployment. The space of conditions (device × environment × codec × platform × style × language × accent × attack family) grows multiplicatively, while training data grow additively. New synthesis tools keep adding new cells, and attackers pick the uncovered ones, so worst-case rather than average performance decides security.

To illustrate, the authors regroup published cross-testing results for the best detector in that benchmark. Errors are low for older synthesisers and jump for 2024 ones. They are worst for conversational audio (meetings, interviews, social media), which is exactly where voice-clone fraud and impersonation happen. They add a conceptual argument: as real and synthetic speech converge, some error is irreducible. They conclude that detectors should be one signal among many. Provenance, liveness or challenge-response checks, and personhood credentials should carry high-stakes decisions such as account recovery or payment approval.

The useful message is narrower than the title. Current detectors trained on benchmark snapshots degraded sharply on newer synthesisers in realistic domains. This matches findings for video in the shared DF26 - We Cannot Tell Fake From Real Anymore. The paper does not show that no future detector can generalise. It also does not test whether the provenance or credential alternatives do better; see [[Personhood Credentials - Artificial Intelligence and the Value of Privacy-Preserving Tools to Distinguish Who Is Real Online]] and [[Contextual Confidence and Generative AI]] for those proposals.

## Key numbers

- 3 detectors; 9 genuine-speech datasets mapped to 6 domains; more than 160 spoof subsets from 2019–2024 (§2; Table 1).
- Error rates jump for 2024 synthesisers across nearly all domains (Figure 2; values shown only graphically).
- ASVspoof 2021 deepfake track: the best system's error jumped on day 43, when evaluation began (Figure 3, from the ASVspoof 2021 paper).

## Methods and limits

- A reanalysis of another team's published results, with no new detector, training or data.
- The methods centre on one detector (Wav2Vec-SCL), but §3 says the 2024 trend holds for all three. Per-detector results are not shown separately.
- Release year stands in for attack sophistication, and dataset stands in for domain. Neither isolates codec, device or accent.
- The equal error rate is not the false-acceptance rate at an operational threshold, nor precision at realistic attack base rates.
- The comparison with spam and malware detection is argued, not tested.
- No comparison with the recommended alternatives (provenance, liveness, credentials).
- The authors have an undisclosed interest in a competing approach (see Who is behind it).
