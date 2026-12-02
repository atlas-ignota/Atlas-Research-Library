---
type: "source"
kind: "paper"
title: "Short-Term Perceptual Training Modulates Neural Responses to Deepfake Speech But Does Not Improve Behavioral Discrimination"
author: ["Yang, Jinghan","Jiang, Haoran","Bai, Yanru","Ni, Guangjian","Teng, Xiangbin"]
issued: "2026-03"
publisher: "eneuro"
link: "https://doi.org/10.1523/ENEURO.0300-25.2026"
doi: "10.1523/eneuro.0300-25.2026"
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
# Short-Term Perceptual Training Modulates Neural Responses to Deepfake Speech But Does Not Improve Behavioral Discrimination

**Provenance.** Original eNeuro behavioral/EEG study found through targeted training searches. Read publisher article and 14-page final PDF. DOI metadata verified. Bib returns a BY-NC-SA link, but the actual final PDF p.2 and current article Footnotes explicitly grant CC BY 4.0; the edition-specific licence is used here. Publisher page gives 9 March 2026; bib supplies issue month. Short-term perceptual training and deepfake speech discrimination - Full text

**Who is behind it.** Tianjin University medical engineering researchers and Chinese University of Hong Kong psychology/Brain and Mind Institute researchers. CUHK faculty competitiveness funding supported the work. Authors declare no competing financial interests. Their optimism about potential future training rests on neural changes despite limited behavioral gains.

## Facts

- Final analysis included "30 participants" after five exclusions (Materials and Methods / Participants). All were native Mandarin speakers, age 20–32, unfamiliar with the three recorded speakers. Original study, published March 2026. ^f1
- Synthesis used "GPT-SoVITS-V3 model" (AI speech stimuli generation), with fine-tuned and non-fine-tuned versions cloning two female and one male speaker. Original methods, 2026 publication; exact generation date/checkpoint is not stated. ^f2
- Training was immediate and labelled: "The training phase lasted ∼12 min" (Experimental procedure, PDF p.6), using nine narrative recordings explicitly labelled human or AI. The second session used "33 novel sentences" and the experiment lasted approximately 60 minutes (same section). Original protocol, 2026; no days/weeks retention measurement. ^f3
- Sensitivity remained low. The Results / Behavioral discrimination paragraph reports fine-tuned-clone d′ .266 before and .341 after; non-fine-tuned .512 before and .764 after. It describes "the main effect of Session" as not significant (publisher HTML; p=.057). Original results, 2026. These are sensitivity values, not percent-correct scores. ^f4
- Within-type gains did not survive correction: no significant differences were found "between the two sessions for any of the speech types" after FDR correction (Results / Behavioral discrimination, publisher HTML). The uncorrected non-fine-tuned result was p=.024; corrected p=.072. Original results, 2026. A nonsignificant test does not establish zero effect. ^f5
- Criterion changed: "a marked transition from negative values in Session 1 to positive values in Session 2" (Results / Behavioral discrimination). The Session effect on criterion was p<.001, and all within-type criterion comparisons survived FDR correction. Original results, 2026. This is response strategy/bias, not improved sensitivity. ^f6
- Temporal response functions differentiated speech after training, but "EEG spectral power and spatial decoding yielded no significant differences between speech conditions" (Discussion). Original neural results, 2026. Neural separability is not a demonstrated improvement in listeners' decisions. ^f7

## Views

- Yang and colleagues propose that training tunes the auditory system to subtle temporal cues that listeners do not yet use successfully in explicit decisions. This is their interpretation of the neural/behavioral dissociation (Discussion). ^v1
- They offer two possible explanations for criterion changes: learning that two thirds of stimuli were AI, or learning acoustic distinctions. Neither is separately identified. They recommend longer/specialized training and additional controls as future work (Results; Discussion). ^v2

## Summary

The study combines pre/post listening judgments with EEG during an approximately one-hour Mandarin session. Thirty retained participants heard human sentences and two classes of GPT-SoVITS-V3 clones, then received about twelve minutes of labelled story exposure and judged novel sentences by the same speakers. Fine-tuning made the clones harder to distinguish. Fine-tuned d′ changed from .266 to .341, and non-fine-tuned d′ from .512 to .764. The overall session effect narrowly missed conventional significance, and no within-type contrast survived false-discovery-rate correction.

The behavioral distinction is especially useful: the intervention changed decision criteria much more clearly than discrimination sensitivity. The authors suggest that listeners may have learned the two-to-one AI prevalence or become more attentive to synthetic cues. The design does not isolate these mechanisms. Some temporal EEG responses changed after training, while spectral and spatial-decoding analyses supplied more limited evidence. Such neural findings do not establish reliable conscious detection.

This is a later-generation, non-English training test that directly separates sensitivity from bias. It does not measure durable learning: the posttest immediately follows training within one session. There is no randomized untrained control group, and the same three speaker identities are used across phases, although sentences change. Small sample size, young listeners, short sentences, and one synthesis system constrain generalization. The source motivates future training experiments; it does not show that delayed warnings or instruction protect people from unfamiliar cloned voices.

## Key numbers

- N=30 retained from 35; roughly 12-minute training; immediate novel-sentence posttest (Methods; f1/f3).
- Fine-tuned d′ .266→.341; non-fine-tuned .512→.764; session p=.057 (Results; f4).
- Non-fine-tuned gain p=.024 uncorrected versus .072 FDR; criterion Session p<.001 (Results; f5/f6).

## Methods and limits

- Original within-person behavioral/EEG study; no untrained randomized control or delayed retention arm. No new-model or new-speaker transfer test.
- The source discusses greater AI responding, but its three target/noise criterion constructions complicate direction comparisons; the empirical criterion shift is recorded separately from the authors' explanation.
- Values above were checked in the Results prose, not inferred from graph positions. No confidence calibration outcome is reported.
