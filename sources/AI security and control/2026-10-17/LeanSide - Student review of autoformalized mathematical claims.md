---
type: "source"
kind: "paper"
title: "LeanSide: A Formally Verified Co-Reasoning System for Natural-language Proofs"
author: ["Guo, Chenjun","Patel, Manooshree","Mehta, Arnav","Kothari, Krishiv","Lu, Thomas","Voss, Niels","Bhattacharyya, Rayna","Donovan, Peter","Hartmann, Bjoern","Ranade, Gireeja"]
issued: "2026-09-30"
publisher: "arXiv"
arxiv: "2610.00760"
link: "http://arxiv.org/abs/2610.00760"
tier: 2
license: "arXiv non-exclusive distribution license; no general redistribution permission verified"
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["AI-assisted proof generation and specification validation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# LeanSide: A Formally Verified Co-Reasoning System for Natural-language Proofs

## Provenance
Found in searches for actual human checking of model-written formal interpretations. Read the helper's v1 PDF, especially §§5, 7–8.1, 9.4–10, then checked the same key passages in v2 (October 6, 2026). The key reviewer results are unchanged in v2. Bib verified. This is adjacent evidence about mathematical-claim interpretation, not a software-contract review trial.

## Who is behind it
UC Berkeley researchers evaluate a system they built and deployed in a university linear-algebra course. The expert assessment uses researchers familiar with the course and its instructor. Participants receive attendance credit; no reward is tied to correctness. Tool builders and course personnel judge their own deployment, limiting independence.

## Facts
- Analyses use "23 sessions" (§5.2, p. 7); participants could not author Lean proofs independently. The paragraph gives 27 total sessions; its exclusion wording can be read as two technical failures, one recording failure and one course-context exclusion, reconciling the 23 analyzed. Original September 2026 report. ^f1
- Students spent the "first 1.5 hours" writing and revising proofs, followed by interview (§5.3, p. 7), with no time limit for an individual question. They were asked after feedback whether the formal interpretation matched their intent and whether feedback was accurate. Original 2026 observational protocol, not an AI-free time comparison. ^f2
- Experts reviewed the natural-language proofs and generated Lean from all sessions (§7, p. 8). Students matched experts on 87% of faithful steps and "83% of unfaithful steps" (§8.1, p. 10); agreement on accurate/inaccurate feedback is reported as 91%/99%. Original 2026 review measurements; the paragraph gives no condition-specific counts or uncertainty, and steps/iterations are clustered within students. ^f3
- Researchers "observed three cases" where students missed an unfaithful claim (§8.1.2, p. 11), all followed by unproductive iterations. Green verification indicators sometimes diverted attention to remaining gray/error steps. Original 2026 session observation, not three production-accepted contract defects. ^f4
- The interface requires users to confirm each interpretation, but students usually checked every step after "resolving all error messages" (§9.4, p. 15). Original 2026 design observation; confirmation clicks do not demonstrate continuous effective review. ^f5

## Views
- Guo and colleagues recommend making faithfulness checks explicit while keeping them light enough to avoid tedious interaction (§9.4). Stronger provers alone would not settle whether formalization preserved the user's claim. ^v1

## Summary
LeanSide lets students write informal mathematical proofs while a backend translates their claims to Lean, searches for checked proofs and translates the result back into natural language. The interface places the student's text next to an interpretation and asks the student whether that is what they meant. This offers observable human inspection of a formalization boundary, even though the people are mathematics students rather than proof engineers reviewing software specifications.

During the observational sessions, researchers asked about faithfulness and feedback correctness after each verification. Expert researchers later assessed the same artifacts and used think-aloud records to code student judgments. Reported student/expert agreement is generally high, including on unfaithful interpretations, but the small number of missed claims demonstrates that a checked step can still be accepted under a changed meaning. In particular, students could focus on gray error indicators and postpone inspecting green steps until the end. A required intent-confirmation control did not eliminate intermediate failures of attention.

These are judgment-agreement and interaction measures under repeated researcher prompting. They are not a blinded sensitivity estimate for unaided expert reviewers, an accepted-software defect rate, or a timing study of contract review. The paper supplies no raw denominators alongside its headline agreement percentages, so precision should not be inferred from them. It also reports technical failures such as a wrong claim being treated as an assumption rather than proved. This reinforces the need to record what was checked, not simply whether the UI became green.

## Key numbers
- §5.2–5.3 p. 7:23 analyzed sessions out of 27, ninety-minute interaction period plus interview (f1–f2).
- §8.1 pp. 10–11:87%/83% agreement on faithful/unfaithful steps; 91%/99% on accurate/inaccurate feedback; three observed missed unfaithful claims (f3–f4).

## Methods and limits
One-course classroom deployment plus think-aloud sessions; all participants received the system. Expert coders double-coded a subset and consulted the instructor on disagreement. No randomized no-assistant group, professional specification reviewers, per-review timing or maintained integration. Intent confirmation is assessed through natural-language interpretations, which may themselves introduce translation errors.
