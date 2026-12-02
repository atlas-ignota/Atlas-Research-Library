---
type: "source"
kind: "paper"
title: "\"Better Be Computer or I'm Dumb\": A Large-Scale Evaluation of Humans as Audio Deepfake Detectors"
author: ["Warren, Kevin","Tucker, Tyler","Crowder, Anna","Olszewski, Daniel","Lu, Allison","Fedele, Caroline","Pasternak, Magdalena","Layton, Seth","Butler, Kevin","Gates, Carrie","Traynor, Patrick"]
issued: "2024-12-02"
publisher: "Proceedings of the 2024 on ACM SIGSAC Conference on Computer and Communications Security"
link: "https://doi.org/10.1145/3658644.3670325"
doi: "10.1145/3658644.3670325"
tier: 2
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
# “Better Be Computer or I'm Dumb”: A Large-Scale Evaluation of Humans as Audio Deepfake Detectors

**Provenance.** Original CCS 2024 user study, found from Barrington's references and read in the 15-page author-hosted conference PDF: https://www.cise.ufl.edu/~butler/pubs/ccs24-warren-deepfake.pdf. DOI metadata verified. Bib dates publication 2 December 2024; the printed conference event was 14–18 October 2024. No full text made because p.1 states: "To copy otherwise, or republish, to post on servers or to redistribute to lists, requires prior specific permission and/or a fee."

**Who is behind it.** University of Florida security researchers with Carrie Gates at Dalhousie University. Funding: NSF CNS-1933208 and CNS-2206950, and ONR-OTA N00014-21-1-2658. Their focus is human-centered detector deployment, rather than a commercial voice product.

## Facts

- "We recruited 1,212 participants" (§3.4), allocated 510 to ASVspoof2021, 432 to Wavefake, and 270 to FakeAVCeleb. Original 2024 study. Each participant classified twenty clips; each sampled clip received three independent responses for voting analyses (§3.3). ^f1
- The stimulus vintage is mainly 2021 datasets: "we only sample from the English portion" of Wavefake; ASVspoof2021 used the deepfake evaluation track; FakeAVCeleb synthetic speech used SV2TTS "as their sole generation algorithm" (§3.1). Original 2024 protocol. These are not contemporary ElevenLabs clones. ^f2
- Individual average accuracy differed by dataset: "Wavefake with a mean accuracy of 65%"; ASVspoof2021 "with a mean of 71%"; FakeAVCeleb "with an average accuracy of 81%" (§4.1). Original 2024 results. These individual rates differ from majority-vote and population-weighted estimates later in the paper. ^f3
- The protocol deliberately withheld feedback: "We also do not inform the participants at any point if their decision was correct" (§3.3 / Self-Training Control). The accuracy plot "does not exhibit any demonstrable change in accuracy as users progress through our survey" (§4.1). Original 2024 observations; this is not a training-effect experiment or delayed retest. ^f4
- The aggregate human classifier favored genuine responses: "FNR scores consistently higher than FPR scores across all datasets" (§4.3). Original 2024 vote-based analysis, not a measured signal-detection criterion. ^f5
- Confidence was separately elicited: "What is your confidence level with your decision? (1-5)" (§3.3). Original 2024 protocol. The qualitative title itself comes from an erroneous high-confidence response; the note does not treat that anecdote as a calibration statistic. ^f6

## Views

- Warren and colleagues warn that a detector-first pipeline can generate alert fatigue, while a human-first screen misses synthetic speech. They advocate evaluating the joined pipeline rather than comparing single accuracy values (§7.1). ^v1
- They suggest training listeners about capabilities such as accents and breathing, while cautioning that training could trade fewer missed fakes for more false alarms (§7.2). This is proposed future work, not a demonstrated intervention benefit. ^v2

## Summary

This study supplies a larger, more varied benchmark for human judgments than small single-voice experiments. The authors sample real and synthetic audio from three popular datasets, collect three judgments for each sampled recording, and analyze both individual performance and a majority-vote classifier. Individual mean accuracy ranges from 65% for Wavefake to 81% for FakeAVCeleb. The paper's rounded 73% headline therefore needs its aggregation context; it should not replace the dataset-specific or class-conditional results.

Participants are aware that audio may be computer generated, but the study avoids feedback and separates datasets to minimize self-training. It finds no clear improvement over the twenty judgments. The authors analyze more than 24,000 explanations, showing that listeners rely on prosody, quality, and intuitions about what computers can produce. Features such as accents, breaths, or background noise sometimes mislead them. Reported cues are correlates of decisions, not independently validated rules for training.

The paper compares human and machine errors and recommends testing actual defensive workflows. Its experimental findings do not evaluate a trained human-machine team, warning effectiveness, or retained learning. The benchmark voices come from earlier research datasets, particularly 2021 releases, so the results should not be generalized as the accuracy for current commercial clones. Population-weighting, majority voting, and individual raw judgments must remain separate.

## Key numbers

- 1,212 retained surveys, twenty judgments each, three responses per audio sample (§3; f1).
- Individual mean accuracy: Wavefake 65%, ASVspoof2021 71%, FakeAVCeleb 81% (§4.1; f3).
- The abstract/intro's 73% is rounded headline performance, not the universal detection rate for a voice clone.

## Methods and limits

- English-only selected audio; convenience online recruitment; earlier benchmark synthesis systems; no training/control contrast or delayed follow-up.
- Numerical findings here use prose. The model-metric table and Figure 4 pooled rates are not transcribed because their estimands differ from individual accuracy; table values were not inferred from extraction order.
