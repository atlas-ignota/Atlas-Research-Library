---
type: "source"
kind: "paper"
title: "Warning: Humans cannot reliably detect speech deepfakes"
author: ["Mai, Kimberly T.","Bray, Sergi","Davies, Toby","Griffin, Lewis D."]
issued: "2023-08-02"
publisher: "PLOS ONE"
link: "https://doi.org/10.1371/journal.pone.0285333"
doi: "10.1371/journal.pone.0285333"
arxiv: "2301.07829"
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
# Warning: Humans cannot reliably detect speech deepfakes

**Provenance.** Original peer-reviewed experiment, found from the assigned question and read in publisher HTML and the 20-page published PDF. DOI metadata verified with bib. The January 2023 arXiv preprint is another version of this work, not a replication. Warning - Humans cannot reliably detect speech deepfakes - Full text

**Who is behind it.** UCL researchers in Security and Crime Science and Computer Science. Mai and Bray received Dawes Centre for Future Crime and EPSRC support; the paper says funders had no role in the research or publication. Authors declare no competing interests. The authors advocate more robust automated detection and crowd checking; those recommendations go beyond their human experiment.

## Facts

- The study recruited 529 fluent listeners for English and Mandarin tasks: "Overall, we recruited 529 participants" (Materials and methods / Participants). Original experiment, reported August 2023. This is the combined sample, not 529 per language. ^f1
- The synthetic voices used pretrained VITS: "In particular, we chose pre-trained VITS models" (Materials and methods / Deepfake stimuli). VITS is the 2021 architecture cited in reference 40, with LJSpeech English and CSMSC Mandarin material, one female voice per language. Exact synthesis/checkpoint dates are not reported; the paper explicitly calls its approach older than the then-current frontier. Original methods, as of 2023. ^f2
- Single-clip overall accuracy differs from the fake hit rate: "Participants made the correct classifications 70.35% of the time in the unary scenario"; "They were better at identifying deepfakes (73% accuracy)"; and "participants correctly identified bona fide examples 67.78% of the time" (Results / Overall performance). Original results, 2023. Thus the abstract's 73% is not overall accuracy. ^f3
- Forced choice between genuine and synthetic versions of the same sentence performed better: "Participants correctly recognized the deepfake audio in 85.59% of trials" (Results / Overall performance). Original results, 2023. This is a paired-reference task, not ordinary single-clip detection. ^f4
- Familiarization was five labelled fake examples immediately before testing: "We showed participants in the treatment group five deepfake utterances before commencing the main detection task" (Procedure / Familiarization treatment). During the task, "We did not give feedback to the participants to inform them if their choices were correct" (Procedure). Original randomized intervention, 2023; no delayed retest. ^f5
- The familiarization regression reports a 3.84-point gain on a confidence-weighted outcome: "The familiarization treatment increases detection accuracy by 3.84% on average" (Results / Training humans to detect deepfakes only helps slightly; p=.001). The preceding methods say decisions were weighted "with their provided confidence scores". Original results, 2023. Do not relabel this as a 3.84-point increase in binary percent correct. ^f6
- The language coefficient was not significant: "Mandarin-speaking participants only outperform their English counterparts by 1.79%, and this effect is not statistically significant" (Results / It is equally challenging to detect deepfakes in Mandarin and English; p=.202). This is the confidence-scaled regression, not proof of language equivalence or a native-versus-nonnative comparison. Original results, 2023. ^f7
- Unary AUROC was 73.83% without and 75.54% with familiarization: "The no familiarization (AUROC = 73.83%) and familiarization curves (AUROC = 75.54%)" (Comparing human performance to automated detectors). Averaging responses per clip gave crowd AUROC 95.51% and 94.04%, respectively (same section). Original 2023 results; AUROC and crowd aggregation are distinct from individual accuracy. ^f8

## Views

- Mai and colleagues interpret false alarms on genuine clips as possibly increased skepticism after the briefing; this is explicitly speculation, not an experimentally isolated warning effect (Overall performance). ^v1
- They recommend reference audio where available, more robust automated detectors, and crowdsourced audio fact-checking. Their conclusion that improving human detection is unrealistic is broader than the tested five-example intervention, two voices, and immediate outcomes (Discussion). ^v2

## Summary

This study isolates auditory detection from political or identity context. Participants judged either one clip as real/fake or which of a matched pair was synthetic. Both languages used a single female speaker and VITS-generated read sentences, with clips lasting two to eleven seconds. Overall single-clip accuracy was 70.35%, with a higher fake hit rate (73%) than correct recognition of real speech (67.78%). Same-sentence reference pairs raised performance to 85.59%, but these are much more informative comparisons than listeners generally possess in an unsolicited call.

Randomized exposure to five labelled fake examples produced a small immediate benefit. Crucially, the regression outcome combines correctness and self-reported confidence. Its 3.84-point estimate must not be compared directly with a raw accuracy gain. The individual unary ROC analysis shows similarly small separation between familiarization conditions. The language coefficient was nonsignificant; this comparison involves fluent groups judging different voices, not a within-listener native-language test.

The paper also compares humans with detectors and with aggregated crowd judgments. These results help characterize task structure but do not validate an operational verification pipeline. The experiment alerts all listeners to synthetic speech, uses a high fake prevalence, and withholds correctness feedback during testing. It measures neither delayed retention nor transfer of training to new synthesis systems. Its older VITS voices are a central limitation when applying the findings to later commercial clones.

## Key numbers

- 529 combined participants; 70.35% unary accuracy; 73% fake hit rate; 67.78% real correct rate (Participants; Overall performance; f1/f3).
- 85.59% matched-pair accuracy (Overall performance; f4).
- +3.84 points on confidence-scaled correctness after five-example familiarization; no delay (intervention regression; f5/f6).
- Unary AUROC 73.83% versus 75.54%; crowd AUROC 95.51% versus 94.04% (ROC analysis; f8).

## Methods and limits

- Original online randomized factorial study; informed listeners, read speech, one identity per language, unlimited replay, no correctness feedback. Not a prevalence-realistic fraud test.
- Confidence, percent correct, hit rate, and AUROC are different outcomes; confidence-weighted regression is not a calibration test or signal-detection criterion estimate.
- All numerical findings above were checked in prose, not inferred from flattened tables. The source's own EER definition is problematic; no EER claim is adopted here.
- No follow-up after days/weeks and no training transfer test across generation models.
