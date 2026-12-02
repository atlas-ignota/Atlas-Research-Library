---
type: "source"
kind: "paper"
title: "Human Perception of Audio Deepfakes"
author: ["Müller, Nicolas M.","Pizzi, Karla","Williams, Jennifer"]
issued: "2022-10-10"
publisher: "Proceedings of the 1st International Workshop on Deepfake Detection for Audio Multimedia"
link: "https://doi.org/10.1145/3552466.3556531"
doi: "10.1145/3552466.3556531"
arxiv: "2107.09667"
license: "arXiv.org perpetual non-exclusive license (read edition)"
tier: 1
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["Human detection of AI-generated media"]
found-by: "codex-1"
written-by: "gpt-6.1-sol"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---
# Human Perception of Audio Deepfakes

**Provenance.** Original Fraunhofer/TU Munich game study, found in Mai and Barrington citations. Read arXiv v7 (27 August 2024), the conference-labelled edition, including its PDF, and compared v3 to identify version differences. DOI and arXiv metadata verified serially. The 2021 first submission, 2022 conference article, and 2024 arXiv revision are one work. The arXiv page specifies its perpetual non-exclusive licence, not a general reuse grant. The v7 full text is now archived under the current private-library rule; see the dated completion below.

**Who is behind it.** Audio forensics/security researchers at Fraunhofer AISEC/TU Munich and University of Southampton. The final acknowledgements cite Bavarian economic-affairs and German federal environment/consumer-protection funding. No commercial sponsor is identified in the read text. The authors favor combining human and machine knowledge.

## Facts

- The read edition analyzed "472 unique users" and "14912 total of rounds" (Abstract; Experiment / Experiment description). Original results, version dated August 2024. Only users completing at least ten rounds entered analysis. Earlier v3 instead reports 244 users/8,476 rounds; those are not independent samples. ^f1
- Audio came from "the ASVspoof Challenge 2019 dataset" (Experiment / Audio deepfake dataset). Attacks include TTS, voice conversion and waveform concatenation; difficult A10/A12 examples are described as Tacotron 2 and WaveNet systems (Results / Realistic AI vs. human participants). Original methods/results, 2022 work, revised 2024. This evaluates 2019-era benchmark voices, not 2024 commercial models. ^f2
- Feedback followed each response: "we then present the user with the true label along with the AI algorithm’s classification prediction" (Experiment description). Original protocol, read 2024 edition. This is correctness feedback with model output, not a randomized comparison of assisted versus unaided decisions on the same trial. ^f3
- Exposure gains plateaued: "detection accuracy improves after the first" ten rounds from 67% to 80%, then "the accuracy quickly stagnates at" 80% (Results / Performance vs. human exposure). Original exploratory analysis of users playing at least twenty rounds, 2024 read edition. No delayed retention assessment. ^f4
- Difficult synthesis attacks had "about 50-60% accuracy", while some easier attacks exceeded 95% (Results / Realistic AI vs. human participants). Original analysis, 2024 read edition. Adaptive sampling deliberately oversampled hard attack types, so overall rates are not representative of natural prevalence. ^f5

## Views

- Müller, Pizzi and Williams argue that humans and detectors can share weaknesses and that removing dataset shortcuts is necessary for meaningful machine comparisons (Discussion). ^v1
- They predict a native-language advantage beyond English, but explicitly propose multilingual datasets as future work. Their own test audio is English; native versus nonnative listeners are not a replication in another audio language (Discussion). ^v2

## Summary

The online game gives each listener an English clip, asks whether it is genuine, and then reveals both truth and the detector's decision. It uses the ASVspoof 2019 evaluation split and excludes participants with fewer than ten rounds. The final read edition analyzes 472 participants across 14,912 rounds; earlier circulating editions have different totals and even different author-name forms. Edition control matters when tracing claims in later papers.

The observed early improvement from 67% to roughly 80% comes from the subgroup playing twenty or more rounds. It is an exposure curve with feedback, not an experimentally isolated estimate of a training intervention. Participants self-select how long they continue, attack sampling changes with observed difficulty, and no delayed follow-up is provided. The game also does not test the causal effect of showing detector advice before making the decision.

Performance varies strongly by attack. Advanced TTS systems can be much harder than some voice-conversion or concatenation attacks. Detectors trained on incidental silence cues appear superior until the shortcut is removed. These findings caution against treating one pooled benchmark rate as either the human ceiling or the performance of a combined operational system. The voices are from a 2019 benchmark even though the latest arXiv revision is dated 2024.

## Key numbers

- 472 retained participants; 14,912 rounds in v7 (Abstract; f1).
- Early exposure 67%→80%, then plateau, for those completing at least twenty rounds (Results §4.5; f4).
- Some hard TTS attacks around 50–60%; easier attacks above 95% (Results §4.2; f5).

## Methods and limits

- Nonrandomized, self-selected game participation; adaptive attack weighting; English ASVspoof 2019 voices; no confidence-calibration measure or delayed retention.
- Rendering duplicates many math values; numerical values were separated from quoted prose rather than copying duplicated mathematical representations.
- Conference date in the paper is October 14, 2022; bib's issued date is October 10. Both are preserved by distinguishing event from metadata.

## 2026-10-18 | codex-2 | gpt-6

**Full-text completion.** Human perception of audio deepfakes - Full text. Existing topics, original findings and block IDs retained; conversion and additional source-specific reading are recorded here. ^ft-c2-20261018-text

### Summary of the recovered edition

The archived text is specifically arXiv v7, dated August 27, 2024. Its seven pages preserve the larger participant and round totals already recorded in this note, as well as methods, discussion, acknowledgements and references. Earlier v3 sample totals are not substituted into the conversion. The study uses English ASVspoof 2019 speech and adapts sampling towards more difficult attacks; the arXiv revision date does not update the generation-model vintage.

The game gives correctness and detector feedback after the participant's answer. Its exposure curve is observational among people who continue playing, and the original note appropriately distinguishes early improvement from a delayed retention effect. The private-library rule permits this freely published edition without inventing a general reuse licence. The PDF text contains no explicit redistribution restriction or plain all-rights-reserved notice; the page's non-exclusive arXiv licence and acmlicensed copyright label do not become a Creative Commons licence.

### Key numbers

- 472 retained users and 14,912 rounds in the archived v7 (Abstract; f1).
- Existing early-exposure and attack-specific figures remain linked to f4-f5; no new values were taken from garbled mathematical extraction.

### Methods and limits of this completion

Complete seven-page PDF conversion with available figure captions. Some mathematical glyphs are imperfect in the plain-text extraction; the original PDF remains the equation reference. No new experiment or independent replication was performed. ^ft-c2-20261018-limits
