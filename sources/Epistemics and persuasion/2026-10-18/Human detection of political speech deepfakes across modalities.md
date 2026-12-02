---
type: "source"
kind: "paper"
title: "Human detection of political speech deepfakes across transcripts, audio, and video"
author: ["Groh, Matthew","Sankaranarayanan, Aruna","Singh, Nikhil","Kim, Dong Young","Lippman, Andrew","Picard, Rosalind"]
issued: "2024-09-02"
publisher: "Nature Communications"
link: "https://doi.org/10.1038/s41467-024-51998-z"
doi: "10.1038/s41467-024-51998-z"
arxiv: "2202.12883"
license: "https://creativecommons.org/licenses/by/4.0/"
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
# Human detection of political speech deepfakes across transcripts, audio, and video

**Provenance.** Original preregistered experiments, located from the assigned question. Read published Nature/Europe PMC article and final PDF. DOI metadata verified. The 2022 arXiv entry is an earlier edition of the same evolving study, not an independent replication. Human detection of political speech deepfakes across modalities - Full text

**Who is behind it.** Researchers associated with MIT's Media Lab and related human-computer interaction/AI research, with Northwestern Kellogg support. Acknowledgements disclose $7,000 from Truepic for participant recruitment in Experiments 2–5 and help signing stimuli, alongside MIT Media Lab member-company and Kellogg support. Authors declare no competing interests. Truepic's provenance business is relevant to the discussion of authenticated media.

## Facts

- The study contains "2215 recruited participants" and "an additional 41,313 non-recruited participants" (Introduction / experimental overview). Original results, 2024 publication, with experiments in 2021–2023. Five experiments were preregistered; the large organic sample was not. ^f1
- The original political deepfakes used human impersonators: "recording professional voice actors reading the script" (Methods / Original presidential deepfakes dataset). Enhanced stimuli used "audio from both a voice actor and a text-to-speech algorithm trained on the speakers’ voices" (Enhanced presidential deepfakes dataset). Reference 70 names ElevenLabs; exact model revision is undisclosed. Original methods, 2024, with enhanced voices tested June 2023. Thus Experiment 1's auditory results do not measure AI voice-clone detection. ^f2
- Experiment 1a's audio condition (with/without subtitles) achieved 81%: "audio (with and without subtitles) at 81% accuracy" (Results / Experiment 1a). These 501 recruited listeners received trial feedback and were told half the items were fake. Original results, collected March–April 2021. ^f3
- For newer text-to-speech stimuli, "With information from audio only, participants are more accurate at 80.5% in Experiment 1a and 65% in Experiment 3" (Discussion). The first value is voice-actor audio; the second is the enhanced TTS experiment, N=1006, June 2023, without trial feedback. Original results, 2024. These cross-experiment values are not an isolated model-version effect. ^f4
- The widely repeated 72% result is audiovisual: the passage lists "enhanced PDD text-to-speech deepfakes" in the sequence whose recognition rate is 72% (Results opening, Figure 1, Experiment 2). Original 2023 experiment, reported 2024. Experiment 2 presented videos with audio, not audio alone. ^f5
- Unprompted suspicion differs from forced-choice correctness: "13.0% of observations of text-to-speech audio are suspected whereas 8.6% of observations of real audio are suspected" (Results / Experiment 5). Original December 2023 experiment, reported 2024. These are free-response-coded suspicion rates, not accuracy. ^f6
- Randomized visual priming increased suspicion of genuine content: "priming increases the false positive rate by 6.3 percentage points" (Results / Experiment 5; p=.001). Its estimated true-positive gain was 7.4 points, p=.057. Original 2023 experiment. This prime was an obvious visual-effects deepfake first versus last; the reported effects pool modalities and are not an audio-only warning effect or delayed retention test. ^f7
- In a voice-actor experiment, participants identified an actor in "55% of observations" for audio and "45% of observations" for video, despite similar overall accuracy (Results / Experiment 4). Original June 2023 experiment. This documents response-bias differences, not TTS detection. ^f8

## Views

- Groh and colleagues argue that additional perceptual channels can help discern fabricated political speech; they reject a simple inference from audiovisual realism to automatic belief. Their claim is bounded to the tested political speeches and media (Discussion). ^v1
- They suggest the main threat may be a single highly polished fabrication rather than the average algorithmic output; this is a risk interpretation, not a measured attack success rate (Discussion). ^v2

## Summary

Five preregistered experiments vary media modality, synthesis source, fake prevalence, and question framing for political speeches. The study's scale and matched speech content make it useful for separating text plausibility from auditory and visual cues. It also demonstrates why a single headline detection rate is misleading. The first experiment used actor impersonations, while the later enhanced dataset used both actors and ElevenLabs TTS in 2023. The 72% TTS recognition result belongs to video-with-audio trials. The discussion reports 65% overall accuracy for audio alone in the later TTS experiment.

Task instructions matter. Early participants were explicitly told the fake base rate and received immediate correctness feedback; later experiments withheld both during testing. Those changes coincide with new stimuli, so they cannot independently establish a training effect. The final experiment avoided asking about authenticity and instead coded spontaneous suspicions. Only 13.0% of fake audio observations elicited suspicion, compared with 8.6% of genuine audio observations. These are vigilance/suspicion measures, not a binary classification test.

The warning-like intervention showed an obvious visual fake first rather than last. It raised false suspicions, with a less certain gain in true suspicions; the estimates are across modalities. The paper therefore supplies evidence about attention and response bias, but no delayed audio-warning retention result. Familiar politicians, scripted political content, and the ability to use semantic expectations also limit transfer to generic synthetic voices or private calls.

## Key numbers

- 2,215 recruited and 41,313 organic participants (overview; f1).
- Audio plus/minus subtitles 81% in actor-based Experiment 1a; audio-only 65% in TTS Experiment 3 (Results and Discussion; f3/f4).
- 72% TTS recognition in audiovisual Experiment 2, not audio-only (f5).
- Unprompted audio suspicion: fake 13.0%, genuine 8.6%; pooled priming +6.3-point false-positive suspicion (Experiment 5; f6/f7).

## Methods and limits

- Source methods identify ElevenLabs but withhold detailed enhancement instructions; no exact model revision is established. Original voices are impersonators, not AI clones.
- Percent correct, confidence-weighted correctness, and coded suspicion are distinct outcomes. No signal-detection criterion or durable training claim is inferred.
- Trials are short political speeches involving recognizable US politicians. The 2021–2023 study dates matter more for stimulus currency than the 2024 publication date.
- A few numerical/regression wording inconsistencies exist in the paper; the note relies on explicit prose descriptions of the outcomes above rather than reconstructing questionable coefficients.
