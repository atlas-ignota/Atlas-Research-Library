---
type: topic
title: "Human detection of AI-generated media"
areas: ["Epistemics and persuasion"]
updated: 2026-10-18
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Human detection of AI-generated media

**Scope.** Human authenticity judgments across audio, video, images and political speech; stimulus/model vintage, language, feedback and classification aggregation. [[Content provenance standards, deployment and limits]] covers machine-origin signals; [[Misinformation inoculation and warning effects]] covers protective warnings, and [[Authentic evidence denial and the liar’s dividend]] covers false suspicion.

**Read this first.** This topic organizes the library source notes and preserves their edition, reading and attribution limits. Original publications were not newly rechecked in this organizing pass.

## Overview

- **Audio-task denominators and training outcomes change the claim.** Mai reports 70.35% overall single-clip accuracy, versus 73% fake recognition and 85.59% paired-reference recognition. Yang's brief training changes response criterion without corrected sensitivity gains, while the Paraguayan study's roughly 60% wording remains ambiguous. [Mai et al. 2023 f3–f6](../sources/Epistemics%20and%20persuasion/2026-10-18/Warning%20-%20Humans%20cannot%20reliably%20detect%20speech%20deepfakes.md) [Yang et al. 2026 f3–f7](../sources/Epistemics%20and%20persuasion/2026-10-18/Short-term%20perceptual%20training%20and%20deepfake%20speech%20discrimination.md) [Giménez Ramos et al. 2026 f5](../sources/Epistemics%20and%20persuasion/2026-10-18/Spanish%20deepfake%20audios%20with%20a%20Paraguayan%20accent.md)
- **Accuracy depends on task and synthesis vintage.** Warren’s dataset-specific individual means range from 65% to 81%; Cooke’s browsing-oriented audio mean is 53.7%. The designs and media differ. [Warren et al. 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Better%20Be%20Computer%20or%20Im%20Dumb%20-%20Human%20audio%20deepfake%20detection.md) [Cooke et al. 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/As%20Good%20as%20a%20Coin%20Toss%20-%20Human%20Detection%20of%20AI-Generated%20Content.md)
- **Commercial-clone evidence is bounded.** San Segundo’s selected Spanish/Japanese clips and 54 listeners yield 59.11% overall accuracy for a specified ElevenLabs model, without a training or retention experiment. [San Segundo et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes%20-%20Language%20and%20speaking%20style.md)
- **Feedback and priming answer separate questions.** Müller’s within-task feedback trajectory has no delayed endpoint; Groh’s modality/priming comparisons distinguish recognition from false suspicion. [Müller et al. revised 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes.md) [Groh et al. 2024 f1–f7](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20detection%20of%20political%20speech%20deepfakes%20across%20modalities.md)

## Facts

### Stimulus, listener and modality comparisons

- Giménez Ramos and colleagues' 450-volunteer study uses Paraguayan journalist voices cloned with Eleven Multilingual v2 from fifteen-second samples. Each listener completes one ten-clip balanced test; the January 2024–January 2026 recruitment window is not longitudinal follow-up. Confidence and accuracy correlate only weakly (ρ=.1065), and the paper's roughly 60% wording is ambiguous enough that a pooled accuracy is not verified in the source note. [Giménez Ramos et al. 2026 f1–f6](../sources/Epistemics%20and%20persuasion/2026-10-18/Spanish%20deepfake%20audios%20with%20a%20Paraguayan%20accent.md)

- Mai and colleagues' 529-listener English/Mandarin study uses older VITS voices. Single-clip overall accuracy is 70.35%, while the fake hit rate is 73% and paired-reference recognition 85.59%. Crowd AUROC differs again from individual accuracy; these tasks do not establish detection of contemporary familiar-voice scams. [Mai et al. 2023 f1–f4, f8](../sources/Epistemics%20and%20persuasion/2026-10-18/Warning%20-%20Humans%20cannot%20reliably%20detect%20speech%20deepfakes.md)
- Groh and colleagues distinguish older voice-actor political speech from newer text-to-speech stimuli: cross-experiment audio accuracy is 80.5% versus 65%, while the often-cited 72% result is audiovisual. Those designs differ in feedback and participants; visual deepfake priming also raises false suspicion of genuine media by 6.3 percentage points, without a significant true-positive gain at .05. [Groh et al. 2024 f1–f7](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20detection%20of%20political%20speech%20deepfakes%20across%20modalities.md)

- Malinka and colleagues' 31-person Czech WhatsApp study records 3.20% spontaneous deepfake reporting, followed by 83.90% correct set identification after disclosure using the same recordings. Suspicion and informed selection are different endpoints; the convenience-sample study has no randomized warning control or delayed retest and does not establish a durable training effect or a current-model detection ceiling. [Malinka et al. 2024 f1, f2](../sources/Epistemics%20and%20persuasion/2026-10-18/Comprehensive%20multiparametric%20analysis%20of%20human%20deepfake%20speech%20recognition.md)

- Cooke and colleagues’ multimodal study covers 1,276 people and 124,187 judgments. Its 53.7% audio-only accuracy differs from the 51.2% cross-modality mean; familiar-language accuracy association is small (d=.06). The browsing-style classification task uses heterogeneous older stimuli, without ordinary scam exposure or a training effect. [Cooke et al. 2025 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/As%20Good%20as%20a%20Coin%20Toss%20-%20Human%20Detection%20of%20AI-Generated%20Content.md)

- Warren and colleagues recruited 1,212 listeners, each judging 20 English clips from ASVspoof2021, Wavefake or FakeAVCeleb. Individual means were 71%, 65% and 81% respectively, distinct from majority-vote estimates; older synthesis datasets and explicit classification limit transfer to current familiar-voice calls. [Warren et al. 2024 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Better%20Be%20Computer%20or%20Im%20Dumb%20-%20Human%20audio%20deepfake%20detection.md)

- San Segundo and colleagues test 54 Spanish/Japanese listeners on 80 ten-second clips, half synthetic, using selected Eleven Multilingual v2 clones made from 1–2 minutes of speech. Overall accuracy is 59.11%, with better recognition of authentic clips; no randomized training, current API snapshot or delayed endpoint was tested. [San Segundo et al. preprint f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes%20-%20Language%20and%20speaking%20style.md)

### Feedback and within-session learning

- Yang and colleagues' thirty-person Mandarin experiment uses GPT-SoVITS-V3 clones and roughly twelve minutes of labeled training. Within-type sensitivity gains do not survive FDR correction, while decision criterion shifts; neural temporal-response differences do not establish better explicit discrimination. Novel sentences are tested in the same session, without delayed retention. [Yang et al. 2026 f1–f7](../sources/Epistemics%20and%20persuasion/2026-10-18/Short-term%20perceptual%20training%20and%20deepfake%20speech%20discrimination.md)

- Barrington and colleagues distinguish an identity task whose 304 listeners were not told about AI from a separately familiarized naturalness task with 300 listeners. Same-identity real/clone judgments reached median 83.3%, while naturalness participants recognized 60.8% of fake and 67.4% of real samples. The 220-speaker bank and two tasks supply no real-call training intervention. [Barrington et al. 2025 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-18/People%20are%20poorly%20equipped%20to%20detect%20AI-powered%20voice%20clones.md)
- Müller, Pizzi and Williams's read 2024 revision reports 472 eligible users and 14,912 audio judgments on ASVspoof 2019 examples. Exploratory accuracy rose from about 67% to 80% after the first ten feedback rounds and plateaued; hard synthesis cases yielded about 50–60%, with adaptive sampling oversampling difficulty. Earlier-version counts are not independent samples, and no delayed retention or randomized assistance effect was tested. [Müller et al. 2022, revised 2024 f1–f5](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes.md)

## Views

## Contradictions

## Key numbers

## Open questions

## Gaps

The source set does not establish protection against ordinary unannounced scams, durable training transfer or current performance across all generator versions. Overall accuracy is distinct from class-conditional error and response bias.

## Sources
- [Comprehensive multiparametric analysis of human deepfake speech recognition](../sources/Epistemics%20and%20persuasion/2026-10-18/Comprehensive%20multiparametric%20analysis%20of%20human%20deepfake%20speech%20recognition.md) · tier 1 · paper · 2024
- [Human detection of political speech deepfakes across transcripts, audio, and video](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20detection%20of%20political%20speech%20deepfakes%20across%20modalities.md) · tier 1 · paper · 2024
- [Human Perception of Audio Deepfakes](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes.md) · tier 1 · paper · 2022
- [People are poorly equipped to detect AI-powered voice clones](../sources/Epistemics%20and%20persuasion/2026-10-18/People%20are%20poorly%20equipped%20to%20detect%20AI-powered%20voice%20clones.md) · tier 1 · paper · 2025
- [Short-Term Perceptual Training Modulates Neural Responses to Deepfake Speech But Does Not Improve Behavioral Discrimination](../sources/Epistemics%20and%20persuasion/2026-10-18/Short-term%20perceptual%20training%20and%20deepfake%20speech%20discrimination.md) · tier 1 · paper · 2026
- [Warning: Humans cannot reliably detect speech deepfakes](../sources/Epistemics%20and%20persuasion/2026-10-18/Warning%20-%20Humans%20cannot%20reliably%20detect%20speech%20deepfakes.md) · tier 1 · paper · 2023

- [As Good as a Coin Toss: Human Detection of AI-Generated Content](../sources/Epistemics%20and%20persuasion/2026-10-18/As%20Good%20as%20a%20Coin%20Toss%20-%20Human%20Detection%20of%20AI-Generated%20Content.md) · tier 2 · paper · 2025
- [\"Better Be Computer or I'm Dumb\": A Large-Scale Evaluation of Humans as Audio Deepfake Detectors](../sources/Epistemics%20and%20persuasion/2026-10-18/Better%20Be%20Computer%20or%20Im%20Dumb%20-%20Human%20audio%20deepfake%20detection.md) · tier 2 · paper · 2024
- [Human perception of audio deepfakes: the role of language and speaking style](../sources/Epistemics%20and%20persuasion/2026-10-18/Human%20perception%20of%20audio%20deepfakes%20-%20Language%20and%20speaking%20style.md) · tier 2 · paper · 2026
- [Evaluation of the Human Capacity to Detect Spanish Deepfake Audios with a Paraguayan Accent](../sources/Epistemics%20and%20persuasion/2026-10-18/Spanish%20deepfake%20audios%20with%20a%20Paraguayan%20accent.md) · tier 2 · paper · 2026