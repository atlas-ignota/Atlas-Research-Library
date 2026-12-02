---
type: "source"
kind: "paper"
title: "Human perception of audio deepfakes: the role of language and speaking style"
author: ["San Segundo, Eugenia","López-Jareño, Aurora","Wang, Xin","Yamagishi, Junichi"]
issued: "2026-11"
publisher: "Speech Communication"
link: "https://doi.org/10.1016/j.specom.2026.103487"
doi: "10.1016/j.specom.2026.103487"
arxiv: "2512.09221"
license: "https://creativecommons.org/licenses/by-nc-nd/4.0/ (read arXiv edition)"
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
# Human perception of audio deepfakes: the role of language and speaking style

**Provenance.** Original Spanish/Japanese listening study. Read the primary preprint PDF at https://arxiv.org/pdf/2512.09221 and checked the publisher abstract. DOI and arXiv metadata verified. First preprint: 10 December 2025; bib assigns the journal to the November 2026 issue, already indexed/accessed 18 October 2026. Exact online-first journal date was not verified. All body-dependent findings below refer to the preprint, not an assumed identical final text. The arXiv helper inverts San Segundo's family name; the document byline and DOI metadata supply the author form used here.

**Who is behind it.** Phonetics Laboratory, Spanish National Research Council (San Segundo, López-Jareño), and Japan's National Institute of Informatics (Wang, Yamagishi). Speech/forensic-phonetics and synthesis expertise. No funding or conflict statement was located in the read preprint; this is not evidence of absence. The paper advocates language- and style-sensitive detection research.

## Facts

- The study includes "54 listeners (28 native Spanish speakers and 26 native Japanese speakers)" and "80 stimuli (50% artificial)" (Abstract, PDF p.2). Original 2025-preprint results. Each ten-second recording varied language, audiobook/interview style, and celebrity familiarity. ^f1
- Voices used "Eleven Multilingual v2" with default settings and "a training audio sample of 1 to 2 minutes" (§2.3.2). At least three candidates were generated and researchers/native collaborators selected one. Original methods, preprint 2025; exact API snapshot and synthesis date are not specified. ^f2
- Mean percent correct was "an average accuracy of 59.11%, with higher performance on authentic samples" (Abstract; Conclusions). Original 2025-preprint result. This is overall classification accuracy, not confidence, sensitivity d′, or a fake-only hit rate. ^f3
- Participants were informed synthetic speech was present, but "did not receive any feedback" and the proportion was not disclosed (§2.1). Original methods, 2025 preprint. No warning/training randomization or delayed retest. ^f4
- The authors found no clear familiarity benefit: "did not find a significant effect of voice familiarity" (§4.1). Original 2025-preprint analysis; familiarity was self-reported rather than objectively verified. ^f5
- The qualitative comparison is confounded by expertise: Spanish listeners included "advanced linguistic training (39 %), a factor absent from the Japanese sample" (§4.2). Original participant description/interpretation, 2025 preprint. A language-group difference cannot automatically be attributed to culture or language structure. ^f6

## Views

- San Segundo and colleagues interpret better correct recognition of authentic clips as suggesting a bias toward genuine responses (§4.1). This is an author interpretation of class-conditional accuracy, not an independently estimated criterion. ^v1
- They argue that style and native-language effects are conditional rather than uniform and recommend balanced listener samples and more varied speech datasets (§4–5). Their phonetic explanations of specific cues remain partly qualitative. ^v2

## Summary

This study extends human detection work to Spanish and Japanese while varying whether speech is read or conversational and whether celebrities are familiar. The synthesis system is identified more precisely than in some earlier commercial-clone studies: Eleven Multilingual v2 with default controls, using one to two minutes of target speech and a selection process among generated candidates. Fifty-four listeners classified eighty ten-second clips; half were synthetic. Overall accuracy was 59.11%, with real clips more often recognized correctly than fake clips.

Native-language and speech-style effects occur in particular conditions rather than following one simple rule. Familiarity with celebrity voices did not significantly improve performance, though recognition was self-reported. Confidence and written explanations were collected separately. Associations between confidence and correctness in some models do not establish calibrated confidence or effective instruction.

The authors emphasize prosodic, spontaneous-speech, and nonverbal cues, but the language groups differ in linguistic expertise: 39% of the Spanish group had advanced training and none of the Japanese group did. Online listening also leaves hardware and ambient conditions uncontrolled. Candidate selection may make these clones more convincing than unfiltered model outputs.

The preprint is not a training study: participants know some clips are synthetic but receive no feedback and no delayed follow-up. Its reference list contains placeholder-looking DOI strings for some earlier papers, so its bibliography should be used as leads only and independently verified. The later journal abstract confirms the broad sample and accuracy result, but methods and detailed results were read in the 2025 preprint edition.

## Key numbers

- N=54 (28 Spanish, 26 Japanese); 80 ten-second clips, 50% synthetic (Abstract, §2; f1).
- Overall accuracy 59.11% (Abstract/Conclusions; f3).
- One-to-two-minute reference audio; at least three candidate clones per target (Voice cloning; f2).
- Advanced linguistic training 39% in Spanish group, absent from Japanese group (Discussion; f6).

## Methods and limits

- Small online sample, selected clones, mixed speech styles and self-reported familiarity; no randomized training or retention test.
- The canonical journal issue date is later than access; no invented online-first date is substituted. Preprint and journal are one work.
- Key numbers use prose; regression tables were not transcribed from flattened extraction. No numerical calibration or response-criterion estimate is claimed.
