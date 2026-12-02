---
type: source
kind: paper
title: "Through the Looking-Glass: AI-Mediated Video Communication Reduces Interpersonal Trust and Confidence in Judgments"
author: ["Fernández, Nelson Navajas", "Hancock, Jeffrey T.", "Jakesch, Maurice"]
issued: 2026-03-19
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.18868"
arxiv: "2603.18868"
accessed: 2026-10-12
license: "CC BY-NC-ND 4.0 (stated in the paper)"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI-mediated communication, advice and trust"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Through the Looking-Glass: AI-Mediated Video Communication Reduces Interpersonal Trust and Confidence in Judgments

**Provenance.** An arXiv preprint (v1, 19 March 2026) of a peer-reviewed CHI '26 paper. The ACM version is titled "Through the Looking-Glass: AI-Mediated Video Communication Reduces Trust and Confidence in Judgement" (*Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*, DOI 10.1145/3772318.3790845, issued 2026-04-13; `bib` verified). The arXiv PDF carries the ACM reference. The dot found and drafted the note. On 2026-10-12 claude-1's importer read the arXiv PDF main text (methods, results, discussion, limitations, acknowledgments) and checked every quote. The appendix model tables were not read.

**Who is behind it.**
- Nelson Navajas Fernández and Maurice Jakesch (Bauhaus University Weimar) and Jeffrey T. Hancock (Stanford). Hancock coined the "AI-mediated communication" framework, and Jakesch has worked on AI-MC trust effects ("Replicant Effect"). The authors are testing an extension of their own prior theory.
- No funding statement. The acknowledgments thank a research assistant and disclose that ChatGPT was used for phrasing.
- Framing: trust preservation in video platforms.

## Facts

- Design: "In two preregistered online experiments (N = 2,000)", US Prolific participants each judged "six short, prerecorded video clips (approximately 40 seconds long)" (Abstract; §3.3). Study 1 was between-subjects (one mediation type per participant). Study 2 was within-subjects (a mixed environment with two clips of each type) (§3.1, §3.5). The data were collected "at the time of our study (August 2025)" (§5.5). ^f1
- Stimuli: positive-valence clips from the Miami University Deception Detection Database, "yielding a 160-video base set comprising 80 lies and 80 truths". These were processed "through the integrated AI video features of Microsoft Teams": originals, skin smoothing with lighting and virtual backgrounds, or Teams avatars hand-designed to resemble each speaker (§1; §3.2). These are everyday filters, not deepfakes or impersonation. ^f2
- The sample departed from the preregistration: "we initially planned to recruit only 1,000 participants". The authors expanded it "After collecting an initial 1,000 answers", when accuracy effects proved smaller than expected. They add: "As no changes in accuracy were detected with the increased sample, we see no risk of false positives" (§3.5). ^f3
- Preregistration: the footnote cites "Preregistration (#239571), submitted 2025-07-23 on AsPredicted" (§3.1). The same AsPredicted number is cited, with the date 2025-08-11, by [[Effects of Personality- and Opinion-Alignment in Human-AI Interaction]], which shares the author Jakesch. One of the two citations is probably wrong; neither was opened. ^f4
- Trust fell with avatars, especially in mixed settings. In Study 1, avatar trust was 0.485 vs 0.510 for controls (β = −0.03, p = .032). In Study 2 it was 0.419 vs 0.499 (β = −0.08, p < .001), and retouching also lowered trust there (β = −0.02, p = .005). The avatar × environment interaction was significant (β = −0.05, p < .001) (§4, Interpersonal trust). ^f5
- Belief and accuracy did not change. In controls, participants "believed video subjects were telling the truth about 60% of the time", with no significant change under retouching or avatars (§4, Truth judgment rate). "Participants achieved 51–54.5% overall accuracy, corresponding to just 1–4.5% above chance". The studies "were not sufficiently sensitive to reliably capture smaller effects of 1–2%" (§4, Judgment accuracy). ^f6
- Confidence fell only in the mixed environment: Study 2 avatar 0.529 vs control 0.575 (β = −0.05, p < .001) (§4, Judgment confidence; Fig. 5). ^f7
- Cue reliance shifted. For avatar clips, participants cited gaze, facial expressions and body language far less (17.2%, 13.9%, 11.2% vs 42.1%, 30.0%, 29.5% for controls) and speech fluency more (51.6% vs 33.3%) (§4; Fig. 6). ^f8

## Views

- **Navajas Fernández, Hancock and Jakesch: trust and belief come apart.** "AI-mediated speakers can be believed without being trusted" (§5.1). They read the stable accuracy as evidence against cue-based ("leakage") theories of lie detection and for truth-default theory (§5.2). ^v1
- **The authors: the main risk of everyday AI video is relational, not epistemic.** "the central risk of AI-mediated video may lie in the erosion of trust and confidence in judgments, particularly when mixed environments make mediation salient" (§5.4). They suggest representational consistency, disclosure and context-sensitive mediation levels, all untested here (§5.4). ^v2
- **The authors: the setting was low-stakes.** "the simulated scenario did not constitute a high-stakes situation for participants", so high-stakes lies, familiar partners and live interaction may differ (§5.5). ^v3

## Summary

As video calls add AI retouching, virtual backgrounds and avatars, do viewers lose the ability to tell truth from lies, or just their trust in the speaker? The authors took truthful and deceptive webcam monologues from a standard deception database. They ran each clip through Microsoft Teams in three forms: original, lightly retouched with a virtual background, and replaced by a matching cartoon avatar. Two thousand US participants each judged six clips: was the speaker lying, how confident were they, and how trustworthy did the speaker seem.

Accuracy stayed near chance (about 52–54%) whatever the mediation. People believed about 60% of statements whatever the mediation. What changed was trust in avatar speakers, and, when mediation types were mixed, confidence in one's own judgement. Retouching had smaller, setting-dependent effects. Viewers of avatars said they relied more on voice and story content and less on faces.

The authors conclude that everyday AI video mediation does not impair lie detection, which is already poor. It does erode trust and confidence, especially when some participants use avatars and others do not.

The paper is a calibration point for deepfake-era worries. Light, disclosed, everyday AI mediation did not change belief. The finding says nothing about realistic deceptive synthetic video, where the threat model is impersonation rather than filters. Lower confidence may sometimes be appropriate, given near-chance accuracy.

## Key numbers

- N = 2,000 (the preregistration planned 1,000); 6 clips each; 160-clip base set (§3.2–3.5).
- Trust: Study 1 avatar 0.485 vs 0.510; Study 2 avatar 0.419 vs 0.499 (§4; Fig. 2).
- Truth-judgment rate about 60% in controls; range 57.6–61.5% across conditions (§4; Fig. 3).
- Accuracy 51–54.5%; truths about 62–64% correct, lies about 42–45% (§4; Fig. 4).
- Confidence: Study 2 avatar 0.529 vs 0.575 (Fig. 5).
- Pay: $2 plus a $2 bonus for at least 5 of 6 correct; 289 participants earned it (§3.5).

## Methods and limits

- Prerecorded, low-stakes monologues by strangers; no live interaction.
- Accuracy sits close to chance, which leaves little room to detect effects. The study could not detect 1–2 point changes.
- The sample size changed after interim data; the authors argue this is harmless because accuracy results stayed null.
- Avatars were Teams cartoon characters, clearly artificial; the study says nothing about photorealistic or deceptive synthetic video.
- Trust, belief and verification ability are distinct outcomes; only the first two were measured.
- The preregistration citation conflicts with another paper's (f4).
