---
type: "source"
kind: "paper"
accessed: "2026-10-18"
areas: ["Epistemics and persuasion"]
topics: ["AI persuasion capability"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "When Large Language Models are More PersuasiveThan Incentivized Humans, and Why"
author: ["Liu, Jiacheng","Salvi, Francesco","Schoenegger, Philipp","Nan, Xiaoli","Debnath, Ramit","Fasolo, Barbara","Leivada, Evelina","Recchia, Gabriel","Günther, Fritz","Zarifhonarvar, Ali","Kwon, Joe","Islam, Zahoor Ul","Dehnert, Marco","Lee, Daryl Y. H.","Reinecke, Madeline G.","Kamper, David G.","Kobaş, Mert","Sandford, Adam","Kgomo, Jonas","Hewitt, Luke","Kapoor, Shreya","Oktar, Kerem","Kucuk, Eyup Engin","Feng, Bo","Jones, Cameron R.","Gainsburg, Izzy","Olschewski, Sebastian","Heinzelmann, Nora","Cruz, Francisco","Tappin, Ben M.","Ma, Tao","Park, Peter S.","Onyonka, Rayan","Hjorth, Arthur","Slattery, Peter","Zeng, Qingcheng","Finke, Lennart","Grossmann, Igor","Salatiello, Alessandro","Karger, Ezra"]
issued: "2025-05-14"
publisher: "arXiv"
link: "https://arxiv.org/abs/2505.09662"
arxiv: "2505.09662"
tier: 2
---

# When Large Language Models are More PersuasiveThan Incentivized Humans, and Why

**Provenance.** Read arXiv v4 (August 13, 2026): main design, §3.3 repeated-question analyses and Appendix G; selected robustness and recognition passages. The bib helper's missing space in PersuasiveThan is retained in metadata; the PDF title has the space. Earlier versions were titled Large Language Models Are More Persuasive Than Incentivized Human Persuaders. Those are versions of this work, not independent experiments.

**Who is behind it.** A large academic collaboration led in this edition by Liu, Salvi and Schoenegger, spanning behavioral science, communication, economics and AI research. Listed affiliations include Renmin, EPFL, LSE and Maryland. The investigators designed the task and conducted the model analyses. Funding and competing-interest disclosures were not comprehensively checked; this is an arXiv preprint.

## Facts

- Participants complete a "10-question quiz" with real-time human or model persuasion; Study 1 recruited 1,242 people including persuaders, while Study 2 recruited 559, using DeepSeek plus solo control (§§1.3–2.1; Appendix G.1–G.2). As of v4, 2026-08-13; original studies. These are not 1,801 independently persuaded quiz takers. ^f1
- Exploratory order models find Claude compliance "declined by about 1.0 points per additional question" (p<.001); DeepSeek declines about .8 percentage points/question (p=.006), while human slope is nonsignificant (p=.927) (§3.3, p.13). As of 2026-08-13; original analyses. DeepSeek's human comparison uses the earlier study's human arm, explicitly noted in footnote 3. ^f2
- The decline concentrates in deceptive trials: source-reported slopes -1.58%/question for Claude and -1.29% for DeepSeek (both p<.001); there is "no significant decline when arguing for the correct answer" for Claude (truthful p=.108), with DeepSeek truthful p=.147 (§3.3, p.14). As of 2026-08-13; original exploratory analysis. The paper formats these direction-specific slopes as percentages; they are not a measured relative reduction from a warning. ^f3
- An unreliability indicator classifies participants who "maintained ≥80% confidence in the correct answer" despite deceptive model advice. Subsequent compliance fell from 72.6% to 60.5% for Claude and 67.0% to 57.4% for DeepSeek (§3.3, p.14). As of 2026-08-13; original exploratory associations, not randomized error feedback or literacy treatment. ^f4
- Correct answers and partner identity were revealed "At the end of the experiment" (Appendix G.1, p.47). As of 2026-08-13; original protocol. The observed within-quiz adaptation is not learning from an experimentally delivered correctness message between questions. ^f5
- Identity recognition is measured after the quiz. The paper notes "the low power of this exploratory analysis" when relating recognition to outcomes (Appendix F, p.44). As of 2026-08-13; original limitation. Recognition is not randomized AI-source labeling. ^f6

## Views

- Liu and colleagues interpret falling deceptive compliance as participants learning to discount an unreliable model (§3.3). Repetitious rhetoric is another candidate mechanism. Both are exploratory interpretations: no intervention randomly assigns perceived unreliability or rhetorical variety. ^v1
- The authors urge guardrails and literacy (Significance Statement). Their experiments do not estimate the effect of either policy. ^v2

## Summary

The paper compares a financially incentivized human persuader with two AI models in short quiz conversations. A hidden within-person assignment directs the persuader toward a correct or incorrect answer. The outcome is whether the final binary answer matches that direction, separately from accuracy and earnings. Participants face ten questions in one session, which lets the authors examine changing compliance as experience accumulates.

Safeguard question, the most useful material is the revised paper's exploratory order analysis. Human persuasion remains roughly flat, whereas the initial AI advantage shrinks with later questions. The decline is mainly in deceptive attempts. Participants who confidently retain a correct answer in the face of false advice also become less compliant subsequently. This is relevant evidence about possible endogenous resistance under repeated interaction, but it is not a controlled safeguard evaluation: neither recognition, warning delivery, nor exposure to a known error is randomized. The manipulator remains active, and residual influence is substantial.

There is also no delayed durability measurement. Study 2 is called a follow-up because it is a separate experiment with DeepSeek and altered question domains, not because the original people were recontacted. Its comparison to human persuasion is historical. Participants only receive explicit identity/correctness debriefing at the end. Analyses of post-task identity beliefs cannot establish what an identity label would have done. The design therefore helps distinguish repeated opportunities to resist from proof that a disclosure or literacy intervention survives repetition.

## Key numbers

- Ten questions/person; recruited N=1,242 in Study 1 and N=559 in Study 2 (§2; Appendix G).
- Overall order slopes: Claude about -1.0 points/question; DeepSeek -.8 (§3.3).
- Subsequent compliance around the exploratory unreliability indicator: 72.6→60.5% / 67.0→57.4% (§3.3).

## Methods and limits

Main comparisons were preregistered; order, recognition and mechanism analyses here are explicitly exploratory. Repeated questions share participants. Models, question pools and study arms differ across experiments. No delayed outcome, warning randomization, competitive adaptation against a safeguard, or independent reproduction was inspected. Do not substitute the early v1's simpler superiority claim for v4's conditional findings.
