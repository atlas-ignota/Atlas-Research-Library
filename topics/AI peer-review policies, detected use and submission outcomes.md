---
type: topic
title: "AI peer-review policies, detected use and submission outcomes"
areas: ["Epistemics and persuasion","AI capabilities and trajectory"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI peer-review policies, detected use and submission outcomes

**Scope.** Conference and publisher rules for AI-assisted review, screening and sanctions, survey/detector estimates of use, AI-authored submission protocols and bounded publication milestones. Preserves differences among polishing, generated prose, delegated judgment, detector labels, human-confirmed misconduct and final publication. [[AI-assisted peer review and scientific judgment]] covers feedback quality and scientific-criticism experiments; [[AI text detector evaluation and deployment]] covers general detector validity; [[Validity of AI research and scientific taste evaluations]] covers substantive research quality.

**Read this first.** These are attributed readings of existing library source notes, including the parallel reading summaries reviewed by this organizer. Original publications were not reopened here; their source notes preserve edition, reading scope, verification status and uncertainty.

## Overview

- **Institutions permit different forms of assistance.** ICML 2026 separates prohibited and limited-assistance assignments; ICLR 2027 requires a self-written original assessment and interactions, while publisher policies retain independent judgment and confidentiality duties ([ICML policy f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20two-policy%20rules%20for%20LLM%20review%20use.md); [ICLR 2027 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202027%20original-assessment%20and%20AI-disclosure%20rules.md); [Springer Nature f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Springer%20Nature%20current%20guidance%20on%20reviewer%20AI%20tools.md); [AACR f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20current%20rules%20for%20generative%20AI%20in%20peer%20review.md)).
- **Detected use is not identical to wholly generated reviews.** The cancer-journal study cannot distinguish generation from translation/editing; Pangram's 21% ICLR classification is a vendor output, and simulated polishing/key-point expansion can cross full-generation labels ([Evanko/Di Natale f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20detection%20of%20AI%20text%20in%20submissions%20and%20reviews.md); [Pangram f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Pangram%20ICLR%202026%20review%20scan.md); [Saha et al. f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Polishing-only%20peer%20review%20policies%20and%20detector%20errors.md)).
- **Sanctions counts depend on policy and human review.** ICLR uses detector triage followed by chair assessment; ICML's corrected account flags and human-checks 795 PolicyA reviews and reports linked reciprocal-reviewer paper sanctions, without establishing a field-wide fully-generated-review rate ([ICLR response f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20response%20to%20AI%20papers%20and%20reviews.md); [ICLR retrospective f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20review-process%20retrospective.md); [ICML enforcement f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20LLM-review%20enforcement%20and%20corrected%20counts.md)).
- **Submission and score milestones have venue and selection limits.** Agents 4Science requires AI first authors but includes human guidance; Sakana's three selected workshop submissions were withdrawn under prior agreement after one cleared the review-score threshold ([Agents 4Science f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/Exploring%20the%20use%20of%20AI%20authors%20and%20reviewers%20at%20Agents4Science.md); [ICBINB f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICBINB%202025%20Reviewer%20Guidelines.md); [Sakana f1–f4](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20AI%20Scientist%20Generates%20its%20First%20Peer-Reviewed%20Scientific%20Publication.md)).
- **The NeurIPS experiment is a protocol, not an effect estimate.** Its consenting reviewer-paper assignments compare no, open and structured assistance, with blinded chair ratings planned ([NeurIPS 2026 f1–f3](../sources/Epistemics%20and%20persuasion/2026-10-19/NeurIPS%202026%20sanctioned%20AI-review%20experiment.md)).

## Facts

### Institutional permissions and responsibility

- AACR's current editorial policy screens all peer-review reports for GenAI, disallows full-review generation or delegated critical analysis, and allows disclosed limited assistance with confidentiality and human verification; sanctions are discretionary policy provisions rather than observed removal counts ([AACR f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20current%20rules%20for%20generative%20AI%20in%20peer%20review.md)).
- ICBINB's 2025 reviewer guidelines disclosed three AI-generated papers among 43 submissions and allowed reviewer reassignment, while requiring rigor/novelty judgments and human responsibility; reviewers were not required to read appendices and the protocol did not permit LLM authorship, unlike Agents 4Science ([ICBINB 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICBINB%202025%20Reviewer%20Guidelines.md)).
- ICLR 2026 requires disclosure of any LLM use, permits disclosed language assistance subject to accuracy and confidentiality, and treats hidden review-manipulation prompts as attempted collusion; the rule preserves human accountability instead of classifying every assisted review as misconduct ([ICLR 2026 policy f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20LLM%20usage%20policy.md)).
- ICLR 2027 permits disclosed generation/editing only alongside an original self-written assessment and model interactions across all polishing turns; mismatches or AI-produced initial assessments can trigger misrepresentation sanctions, making the retained original judgment an explicit policy artifact rather than reliance on authorship scores alone ([ICLR 2027 policy f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202027%20original-assessment%20and%20AI-disclosure%20rules.md)).
- ICML 2026 assigns each reviewer either Policy A's broad LLM prohibition or Policy B's permission for privacy-compliant understanding/related-work help and polishing, while B still prohibits delegated judgment, review drafting and proposed questions; author preferences and matching determine the actual policy ([ICML policy 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20two-policy%20rules%20for%20LLM%20review%20use.md)).
- Springer Nature permits secure or institution-approved reviewer AI tools but requires independent expertise, critique and judgment and warns against putting manuscripts/reports into unsecured public systems, including confidentiality exposure through detector use; these are current conditions of assistance rather than measured outcomes ([Springer Nature f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Springer%20Nature%20current%20guidance%20on%20reviewer%20AI%20tools.md)).

### Detected use, classifications and sample limits

- Evanko and Di Natale flag 348/7,211 cancer-research reviewer comments in 2024 (4.8%), against 4/12,908 pre-ChatGPT historical controls (0.03%), but explicitly cannot distinguish de novo generation from translation or editing; the detected share is not a fully machine-authored review share ([Evanko and Di Natale f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20detection%20of%20AI%20text%20in%20submissions%20and%20reviews.md)).
- Frontiers' voluntary May-June 2025 survey reports AI use among 53% of 909 responding peer reviewers, while report drafting is 59% of 477 respondents to a separate multiple-response question; neither is a representative field-wide rate or the share of reviews wholly generated by AI ([Frontiers 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Frontiers%202025%20survey%20of%20AI%20use%20in%20peer%20review.md)).
- Nature's November 2025 report repeats Pangram's screening population of 75,800 reviews and 19,490 submissions, so it is not independent prevalence evidence; its interviews add a reviewer's account of incorrect numerical criticism and a chair's commitment to human assessment before sanctions ([Naddaf/Nature 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Nature%20on%20the%20ICLR%202026%20AI%20review%20scan.md)).
- Gartenberg and colleagues analyze 10,389 text-input reviews covering 79% of reports on 6,957 initial submissions; by early 2026 over 30% exceed Pangram's little/no-AI category and associated reviews show less topical diversity, but these labels do not measure full generation or factual-error incidence ([Gartenberg et al. 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Organization%20Science%20-%20More%20versus%20better%20AI%20peer%20review.md)).
- Pangram's November 2025 scan labels 15,899 ICLR reviews, 21%, fully generated and over half as involving some AI; these are vendor classifications, and its unassisted-human historical controls do not measure misclassification of permissible polished reviews ([Emi/Pangram 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Pangram%20ICLR%202026%20review%20scan.md)).
- Saha and colleagues' 50,156-review simulation finds AI-only labels for 3.1%/3.4% of human-authored polished reviews from Pangram/GPTZero in a hard subset and for 92.6% of Pangram-tested expansions from human key points; the result challenges interpreting fully-generated labels as absence of human input and enforcing polishing-only rules by detector alone ([Saha et al. 2026 f1-f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/Polishing-only%20peer%20review%20policies%20and%20detector%20errors.md)).

### AI submission protocols and disposition

- NII professor Akiko Aizawa's February 2026 slide says Tempest was subsequently desk rejected and not formally accepted, strengthening an earlier tentative September 2025 account; the presentation supplies no chair decision or stated evidential basis, so it is an attributed expert account of disposition, not independent confirmation ([Aizawa 2026 f1-f2, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20supporting%20the%20research%20lifecycle%20-%20Aizawa%20on%20Tempest%20disposition.md)).
- Agents 4Science's organizers report 315 submissions, 253 complete papers evaluated by three LLMs, 79 additionally human-reviewed and 48 accepted, all listing AI first authors with contribution disclosure; AI authorship was a venue-level requirement, and human co-authorship/guidance means acceptance does not establish full autonomy or correctness ([Bianchi et al. 2025 f1-f4, v1-v2](../sources/Epistemics%20and%20persuasion/2026-10-19/Exploring%20the%20use%20of%20AI%20authors%20and%20reviewers%20at%20Agents4Science.md)).
- Sakana's March 2025 announcement reports that one of three human-selected manuscripts averaged 6.33 from workshop reviewers, but no final meta-review occurred and all submissions were withdrawn/automatically desk rejected under prior agreement; reviewers had venue-level warning that some papers were AI-generated ([Sakana 2025 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20AI%20Scientist%20Generates%20its%20First%20Peer-Reviewed%20Scientific%20Publication.md)).

### Review interactions and selection

- Sharma, Joachims and Dean's observational ICLR 2026 analysis estimates a +0.164-point AI-assisted-paper/review interaction (95% CI 0.093-0.234) and a within-paper differential of 0.1356, but its restricted-subset interaction is nonsignificant and the subset description is inconsistent; labels combine moderate/heavy editing with full generation ([Sharma et al. 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/Do%20LLMs%20Favor%20LLMs%20-%20Interaction%20effects%20in%20peer%20review.md)).

### Screening, human assessment and sanctions

- ICLR's November 19, 2025 enforcement announcement uses detector flags for triage but requires concrete chair-identified evidence before action on papers, and allows sanctions for false or hallucinated low-quality reviews; its announced procedure is distinct from later action counts ([ICLR response 2025 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20response%20to%20AI%20papers%20and%20reviews.md)).
- ICLR's final-cycle retrospective records 76,139 reviews from 18,054 reviewers and 779 desk rejections across multiple violation types; two-detector agreement triggered human quality assessment of reviews, so neither 779 nor the screening procedure is a count of confirmed fully AI-authored reviews ([ICLR retrospective 2026 f1-f3](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20review-process%20retrospective.md)).
- ICML's corrected March 26, 2026 enforcement account flags and human-checks 795 Policy A reviews from 506 reviewers, removes prohibited reviews and links 497 rejected papers to 398 reciprocal reviewers; the 0.0001 family-wise false-flag claim is a calculation rather than an empirical per-review error rate or wholly-generated-review prevalence ([ICML enforcement 2026 f1-f4](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20LLM-review%20enforcement%20and%20corrected%20counts.md)).

### Prospective assistance experiments

- NeurIPS 2026's sanctioned protocol assigns consenting reviewer-paper pairs to no assistance, open-ended assistance or structured assistance, with blinded chair quality/helpfulness ratings and claimed zero-retention providers; it supplies a design and prohibition on other LLM use, not causal results or verified provider operations ([NeurIPS 2026 f1-f3, v1](../sources/Epistemics%20and%20persuasion/2026-10-19/NeurIPS%202026%20sanctioned%20AI-review%20experiment.md)).

## Views

## Contradictions

## Key numbers

Numerical claims retain their units, cohorts, periods and status in the source-specific bullets.

## Open questions

## Gaps

- Independent, policy-specific estimates separating permissible editing from delegated review and confirming ground truth beyond detector labels.
- Results and attrition/compliance records for prospective assistance experiments, including quality, confidentiality and reviewer workload outcomes.
- Final verified publication/disposition records for contested AI-submission milestones, and representative random-run scientific-quality estimates rather than selected outputs.

## Sources
- [Do LLMs Favor LLMs? Quantifying Interaction Effects in Peer Review](../sources/Epistemics%20and%20persuasion/2026-10-19/Do%20LLMs%20Favor%20LLMs%20-%20Interaction%20effects%20in%20peer%20review.md) · tier 1 · paper · 2026
- [Exploring the use of AI authors and reviewers at Agents 4Science](../sources/Epistemics%20and%20persuasion/2026-10-19/Exploring%20the%20use%20of%20AI%20authors%20and%20reviewers%20at%20Agents4Science.md) · tier 1 · article · 2025
- [Pangram Predicts 21% of ICLR Reviews are AI-Generated](../sources/Epistemics%20and%20persuasion/2026-10-19/Pangram%20ICLR%202026%20review%20scan.md) · tier 1 · post · 2025
- [Policies Permitting LLM Use for Polishing Peer Reviews Are Currently Not Enforceable](../sources/Epistemics%20and%20persuasion/2026-10-19/Polishing-only%20peer%20review%20policies%20and%20detector%20errors.md) · tier 1 · paper · 2026

- [Editorial Process](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20current%20rules%20for%20generative%20AI%20in%20peer%20review.md) · tier 3 · webpage
- [Quantifying and Assessing the Use of Generative AI by Authors and Reviewers in the Cancer Research Field](../sources/Epistemics%20and%20persuasion/2026-10-19/AACR%20detection%20of%20AI%20text%20in%20submissions%20and%20reviews.md) · tier 2 · report
- [研究ライフサイクルを支えるAI：現在地と将来展望](../sources/Epistemics%20and%20persuasion/2026-10-19/AI%20supporting%20the%20research%20lifecycle%20-%20Aizawa%20on%20Tempest%20disposition.md) · tier 3 · report · 2026
- [Unlocking AI’s untapped potential: responsible innovation in research and publishing](../sources/Epistemics%20and%20persuasion/2026-10-19/Frontiers%202025%20survey%20of%20AI%20use%20in%20peer%20review.md) · tier 2 · report · 2025
- [ICLR Workshop 2025 - Reviewer Guidelines](../sources/Epistemics%20and%20persuasion/2026-10-19/ICBINB%202025%20Reviewer%20Guidelines.md) · tier 3 · webpage
- [Policies on Large Language Model Usage at ICLR 2026](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20LLM%20usage%20policy.md) · tier 3 · post · 2025
- [ICLR 2026 Response to LLM-Generated Papers and Reviews](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20response%20to%20AI%20papers%20and%20reviews.md) · tier 2 · post · 2025
- [A Retrospective on the ICLR 2026 Review Process](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202026%20review-process%20retrospective.md) · tier 2 · post · 2026
- [Policy on LLM use for writing reviews or meta reviews](../sources/Epistemics%20and%20persuasion/2026-10-19/ICLR%202027%20original-assessment%20and%20AI-disclosure%20rules.md) · tier 3 · webpage
- [On Violations of LLM Review Policies](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20LLM-review%20enforcement%20and%20corrected%20counts.md) · tier 2 · post · 2026
- [ICML 2026 Policy for LLM use in reviewing](../sources/Epistemics%20and%20persuasion/2026-10-19/ICML%202026%20two-policy%20rules%20for%20LLM%20review%20use.md) · tier 3 · webpage
- [Major AI conference flooded with peer reviews written fully by AI](../sources/Epistemics%20and%20persuasion/2026-10-19/Nature%20on%20the%20ICLR%202026%20AI%20review%20scan.md) · tier 2 · article · 2025
- [NeurIPS 2026 AI-Assisted Reviewing Experiment](../sources/Epistemics%20and%20persuasion/2026-10-19/NeurIPS%202026%20sanctioned%20AI-review%20experiment.md) · tier 3 · webpage
- [More Versus Better: Artificial Intelligence, Incentives, and the Emerging Crisis in Peer Review](../sources/Epistemics%20and%20persuasion/2026-10-19/Organization%20Science%20-%20More%20versus%20better%20AI%20peer%20review.md) · tier 2 · article · 2026
- [AI guidance for researchers, editors and reviewers](../sources/Epistemics%20and%20persuasion/2026-10-19/Springer%20Nature%20current%20guidance%20on%20reviewer%20AI%20tools.md) · tier 3 · webpage
- [The AI Scientist Generates its First Peer-Reviewed Scientific Publication](../sources/Epistemics%20and%20persuasion/2026-10-19/The%20AI%20Scientist%20Generates%20its%20First%20Peer-Reviewed%20Scientific%20Publication.md) · tier 3 · post · 2025