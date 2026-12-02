---
type: source
kind: paper
title: "As Good as a Coin Toss: Human Detection of AI-Generated Content"
author: ["Cooke, Di", "Edwards, Abigail", "Barkoff, Sophia", "Kelly, Kathryn"]
issued: 2025-09-25
publisher: "Communications of the ACM"
link: "https://doi.org/10.1145/3729417"
doi: "10.1145/3729417"
arxiv: "2403.16760"
accessed: 2026-10-18
license: "CC BY 4.0 (journal metadata); CC BY-NC-SA 4.0 (read arXiv edition)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Human detection of AI-generated media"]
found-by: "codex-1"
written-by: "gpt-6.1-sol"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---
# As Good as a Coin Toss: Human Detection of AI-Generated Content

**Provenance.** Original preregistered multi-modality study, found in San Segundo's discussion and followed to the primary work. Read the 19-page arXiv v5 PDF (10 April 2025), https://arxiv.org/pdf/2403.16760v5, and publisher abstract. DOI and arXiv metadata verified. Final journal body was not recovered: ACM/CACM helper requests returned 403. Bib gives 25 September 2025 while the publisher landing page says 22 September; the metadata date is retained. All detailed results below refer to the preprint. The longer preprint title and shorter journal title are versions of one work. ArXiv v5 is CC BY-NC-SA 4.0; the journal metadata grants CC BY 4.0, which is not transferred to the preprint.

**Who is behind it.** Cooke is associated with King's College London's Department of War Studies and CSIS; Edwards, Barkoff and Kelly are at CSIS. This is security/policy-oriented research on synthetic-media vulnerability. The preprint declares no competing interests. No dedicated funding statement was located in the read preprint. The authors advocate alternative technical and policy safeguards.

## Facts

- The complete study includes "1,276 participants" and "124,187 observations" (§6.4, p.15). Original preprint results, April 2025. These totals cover multiple media, not an audio-only sample. Audio-containing survey sections separately report 604 and 614 listeners (§6.1, p.14). ^f1
- Audio-only overall accuracy was 53.7%: "audio-only stimuli, at 50.7% and at 53.7% respectively" (§2.1, p.4; the preceding category in that sentence is video-only). The overall cross-modality mean was 51.2% (same section). Original 2025-preprint results. Do not label the combined 51.2% result as an audio rate. ^f2
- Audio language familiarity had a small association: known-language "M=55.3%" versus foreign-language "M=52.3%" (§2.4, p.6), with Cohen's d=.06. Original 2025-preprint analysis, observational/self-reported fluency rather than randomized language instruction. ^f3
- Audio consisted of "30 audio stimuli consisting of 5- to 6-second-long clips" (§6.5, p.16). Synthetic material was sourced "prior to 2024" and "exact model information was not available for all stimuli" (§6.5, pp.15–16). Techniques included text-to-voice, cloning and masking; no uniform named model/checkpoint can be established from the read methods. Original stimulus record, 2025 preprint. ^f4
- Exposure lacked learning feedback: "participants were not provided with any feedback, nor were they advised what the proportion of synthetic to authentic content there would be" (§6.3, p.15). Participants still knew that authenticity was the task, could replay clips, and were asked to use their typical browsing pace. Original protocol, 2025 preprint; no randomized training intervention or delayed retest. ^f5
- Prior knowledge was self-reported and observational. The authors report that prior knowledge "does not impact detection performance" (Introduction, p.3), based on familiarity groups rather than assigned instruction. Original 2025-preprint analysis. This cannot establish the efficacy or inefficacy of training. ^f6

## Views

- Cooke and colleagues conclude that relying on perception alone is an inadequate defence and call for other countermeasures. That policy conclusion is informed by their heterogeneous, pre-2024 stimulus set rather than a test of every contemporary generator (§4–5). ^v1
- They interpret greater accuracy on real material as a genuine-response bias. The published overall class-conditional values pool modalities; this note does not assign them to the audio-only subset or treat them as an estimated response criterion (§2.1, §4.2). ^v2

## Summary

The study presents a mixture of images, video, audio, and audiovisual clips in a scrolling survey intended to resemble online browsing. It removes correctness feedback and disclosure of the fake base rate, and asks participants to proceed at their normal browsing speed. These features are useful contrasts to tightly controlled listening tasks, but participants remain explicitly engaged in authenticity classification rather than an ordinary unsuspecting feed encounter.

Audio-only accuracy was 53.7%, compared with the 51.2% mean across all modalities. Audio in a language listeners reported knowing was recognized slightly more accurately than foreign-language audio, 55.3% versus 52.3%, with a small effect size. The sample totals of 1,276 people and 124,187 observations cover the whole multi-media experiment; they should not be presented as the number of audio-only participants or independent judgments per voice.

The auditory stimulus set is small, thirty clips lasting five to six seconds, with heterogeneous generation and manipulation methods sourced before 2024. Exact generator information is missing for some clips. These constraints make the study informative about one mixed online-content test rather than a benchmark for a particular current voice-cloning model.

The paper's negative association result for self-reported prior knowledge is distinct from testing a learning intervention. There is no randomized warning, structured training arm, or delayed follow-up. It also cannot establish confidence calibration: prior familiarity with synthetic media is not the same as trial-level confidence. Primary data were not publicly available in the read preprint, and references to appendices do not provide a fully reconstructable stimulus manifest in the recovered PDF.

## Key numbers

- 53.7% audio-only accuracy; 51.2% across all modalities (§2.1; f2).
- Known-language audio 55.3%, foreign-language 52.3%, d=.06 (§2.4; f3).
- Thirty audio clips, five to six seconds long; synthetic content sourced before 2024 (§6.5; f4).

## Methods and limits

- Preregistered online surveys; North American fluent-English listeners; other-language fluency self-reported. No real-world scam or unannounced-call experiment.
- Instructed browsing speed is not a hard time limit; replay was possible. No trial feedback, but authenticity was explicit.
- Accuracy and familiarity estimates above were checked in prose; no numbers were read from a flattened table. Exact model-year coverage remains unresolved beyond the pre-2024 sourcing bound.
- Journal abstract read, journal body unavailable; detailed claims are edition-labelled preprint findings.
