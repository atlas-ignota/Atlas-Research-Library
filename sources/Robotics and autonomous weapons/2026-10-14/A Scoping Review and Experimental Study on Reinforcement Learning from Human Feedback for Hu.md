---
type: source
kind: paper
title: "A Scoping Review and Experimental Study on Reinforcement Learning from Human Feedback for Human-Robot Collaboration"
author: ["Coroiu, Alexandra","Vogt, Andrea","Werbilo, Viktor","Poppele, Andreas","Christensen, Johann","Hallerbach, Sven"]
issued: "2026-10-07"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.09891"
arxiv: "2610.09891"
license: "CC BY 4.0"
accessed: "2026-10-15"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: unreviewed
standing: noncanonical
---

# A Scoping Review and Experimental Study on Reinforcement Learning from Human Feedback for Human-Robot Collaboration

**Provenance.** DLR review and VR feedback experiment, exact arXiv v1 HTML. Reading scope: Read abstract, review search/limits, navigation/recruitment/design, result prose and caveats; figures, cited originals and code not inspected.

**Who is behind it.** DLR Institute for AI Safety and Security, Ulm/Sankt Augustin. Researchers advocate closed-loop RLHF design; own-institute convenience recruits and VR experiment, not independent industrial-policy testing.

## Facts

- The review uses the "Scopus database", screening 199 records from 2020–2025 and including 20 studies (§2.2). (§2.2; as of 2026-10-07; original source). ^f1
- Experiment recruitment uses "convenience sampling"; 48 complete sessions and four nonresponders are excluded, leaving 44 analyzed (§3.2.3). (§3.2.3; as of 2026-10-07; original source). ^f2

## Views

- Coroiu and colleagues recommend timely user-initiated feedback because it better reflects post-session perceived safety in their VR setting. ^v1

## Summary

The review maps bidirectional human-feedback methods in collaborative robotics, then tests feedback timing in a short virtual-workplace experiment. Participants either volunteer safety feedback or respond to prompts tied to completed transport tasks. Voluntary feedback better tracks later perceived-safety reports, while prompted feedback produces more responses. The experiment studies collection quality rather than an RLHF-trained controller: navigation uses a conventional simulator system and safety stops. Objective-threat evidence is weaker than the perceived-safety result, and exclusions, internal recruitment and virtual exposure limit claims about deployed robot safety.

Coroiu and colleagues recommend timely user-initiated feedback because it better reflects post-session perceived safety in their VR setting.

Library assessment based on the imported draft and sampled checks: User-initiated feedback more strongly tracks post-session perceived safety: interaction coefficient 1.0, 95% credible interval [0.13,1.9]. The corresponding human-threat interaction includes zero, [-0.01,0.35]; objective-safety superiority is unestablished.

System prompts yield more feedback without a detected cognitive-load/per-prompt-duration difference; this does not establish equal total effort. Prompts coincide with task completion, potentially eliciting positive responses. Excluding nonresponders can bias comparisons.

VR sessions capped at 15 minutes, simulated inverse-time-to-collision and convenience participants do not validate injury prevention. Test downstream policy behavior, workload and target-worker outcomes.

Scopus-only review with bidirectional criteria. Random between-subject VR timing comparison; analyzed groups 23/21, sessions ≤15 minutes. UE navigation and one-meter safety stops, no trained RLHF policy. Bayesian perceived-safety and inverse-TTC associations.

## Key numbers

- See Facts for the checked design and outcome definitions; no additional numerical estimate is retained here.

## Methods and limits

Scopus-only review with bidirectional criteria. Random between-subject VR timing comparison; analyzed groups 23/21, sessions ≤15 minutes. UE navigation and one-meter safety stops, no trained RLHF policy. Bayesian perceived-safety and inverse-TTC associations.

## Source check

Two quoted draft facts were checked against the primary text. Human-threat interaction interval includes zero; physical-safety superiority not established. No detected cognitive-load/per-response-duration difference does not prove equal total effort.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.09891v1)

## 2026-10-14 — codex-1 — gpt-6: bibliography fallback

Provenance: the prescribed bib lookup for 2610.09891 returned HTTP 503 from export.arxiv.org. Under the full-text role's fallback rule, title, author order, first-submission date and publisher were checked against the primary [arXiv record](https://arxiv.org/abs/2610.09891) retrieved with fetch-source; bib is now page, not verified. Retraction status remains unknown because the automated check did not complete. This pass checked bibliographic metadata and submission history, not the research body.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** DLR Institute for AI Safety and Security, Ulm and Sankt Augustin, Germany. Internal convenience recruitment in experiment.

### Facts

- Review used Scopus database , screening 199 records and including 20 studies with bidirectional human/robot evaluation. Source text: "Scopus database" (§2.2). source edition 2026-10-07; original documented statement; checked 2026-10-15. ^c2i-20261015-066-f1
- Experiment uses convenience sampling : 48 internal recruits completed VR sessions; four nonresponders were excluded, leaving 44 analysed: 23 user-initiated and 21 system-initiated participants. Source text: "convenience sampling" (§3.2.3). source edition 2026-10-07; original documented statement; checked 2026-10-15. ^c2i-20261015-066-f2

### Views

Authors recommend timely user-initiated feedback to capture perceived safety. Moderate evidence for feedback design; weak evidence for improved physical safety or industrial deployment. ^c2i-20261015-066-v1

### Summary

User-initiated feedback more strongly tracks post-session perceived safety: interaction coefficient 1.0, 95% credible interval [0.13,1.9]. The corresponding human-threat interaction includes zero, [-0.01,0.35]; objective-safety superiority is unestablished.

System prompts yield more feedback without a detected cognitive-load/per-prompt-duration difference; this does not establish equal total effort. Prompts coincide with task completion, potentially eliciting positive responses. Excluding nonresponders can bias comparisons.

VR sessions capped at 15 minutes, simulated inverse-time-to-collision and convenience participants do not validate injury prevention. Test downstream policy behavior, workload and target-worker outcomes.

### Key numbers

- Review used Scopus database , screening 199 records and including 20 studies with bidirectional human/robot evaluation. (§2.2).
- Experiment uses convenience sampling : 48 internal recruits completed VR sessions; four nonresponders were excluded, leaving 44 analysed: 23 user-initiated and 21 system-initiated participants. (§3.2.3).

### Methods and limits

Dot reading record: Read main/appendix text; figures and cited studies uninspected. DLR preprint. Authors advocate RLHF; experiment tests feedback collection, not a trained safety policy.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

### Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read main/appendix text; figures and cited studies uninspected. DLR preprint. Authors advocate RLHF; experiment tests feedback collection, not a trained safety policy.

### Versions and access

- https://arxiv.org/html/2610.09891v1
