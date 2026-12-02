---
type: "source"
kind: "paper"
title: "Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not"
author:
  - "Carro, Maria Victoria"
  - "Mester, Denise Alejandra"
  - "Nieto, Facundo"
  - "Stanchi, Oscar Agustín"
  - "Bergman, Guido Ernesto"
  - "Marraffini, Giovanni Franco Gabriel"
  - "Borrell, Trinidad"
  - "Freire, Guido"
  - "Machulsky, Joaquín Salvador"
  - "Leiva, Mario Alejandro"
  - "Lopez, Ana"
  - "Spinelli, Nicolas"
  - "Forziati Gangi, Luca Nicolás"
  - "Sprejer, Eitan"
  - "Barrera-Lemarchand, Federico"
  - "Simari, Gerardo"
  - "Martinez, Maria Vanina"
issued: "2026-10-20"
publisher: "arXiv"
arxiv: "2610.28539"
link: "https://arxiv.org/abs/2610.28539"
license: "https://creativecommons.org/licenses/by/4.0/"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI security and control"
topics: ["Collective epistemics interventions"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2610.28539v1"
---

# Humans Correct Their Judgments Through Debate, but Weaker AI Models Do Not

## Provenance
Exact arXiv 2610.28539v1 HTML, 20 October 2026, CC BY 4.0. Original table rows and adjusted tests were checked. The byline is retained where bibliography metadata normalizes accents or compound names. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Multi-institution academic authors including UBA/FAIR-IALAB and CONICET. Funding is disclosed from Centro de Estudos em Governança de Inteligência Artificial and Kairos Pathfinder Program; Zurich AI Safety awarded Anthropic API credits. The authors wrote statement materials without domain-expert verification.

## Facts
- Unconditioned Claude Sonnet 4 accuracy falls 85.26% to 78.95% across 190 judgments; "Holm-adjusted McNemar’s test" gives p=.068, not significant (Table 11). As of 2026-10-20. Original author-reported study. ^f1
- Three-Sonnet panels with induced priors and consensus decline 48.96% after debate to 44.04% after deliberation, 386 panels, adjusted p=.022 (Tables 14–15). Here "n counts panels"; 4.1% without agreement count as incorrect (§D.3.3). This measures added deliberation, not debate alone. As of 2026-10-20. Original author-reported study. ^f2
- Human in-subtopic judgments improve 41.30% to 57.61%, n=92, adjusted p=.028 (Table 5, "Debate In-subtopic"). As of 2026-10-20. Original author-reported study. ^f3
- Statements were "not verified by domain experts" (§7); induced priors may create instruction conflicts. As of 2026-10-20. Original author-reported study. ^f4

## Views
- Carro and colleagues interpret their protocols as evidence that debate can improve human judgments while weaker AI judges may deteriorate. Their own tables show model- and protocol-dependent outcomes, including improvements elsewhere; they do not establish universal AI-judge failure (§7; Tables 5, 11, 14–15). ^v1

## Summary
The experiment compares human and AI judging before and after exposure to arguments across one hundred scientific and technical subtopics. Claude Opus 4.5 debaters defend assigned positions; conditions vary induced priors, argument order and panel deliberation. For unconditioned Claude Sonnet 4, accuracy falls from 85.26% to 78.95% over 190 judgments, but the Holm-adjusted McNemar test has p=.068 (Table 11). This result should not be described as statistically significant. In a separate three-judge condition, accuracy falls from 48.96% after debate to 44.04% after added consensus deliberation across 386 panels, adjusted p=.022 (Tables 14–15). That comparison tests the added deliberation stage, not debate alone.

Human in-subtopic judgments improve from 41.30% to 57.61% for ninety-two judgments, adjusted p=.028 (Table 5). Population and aggregation matter: some tables count panels, unresolved agreement is counted incorrect, and majority after debate differs from final consensus. Statements were authored without domain-expert verification, and induced priors can introduce instruction conflicts. Capability gaps are proxied with general benchmarks rather than direct debater accuracy on these tasks. Fixed assigned positions and inference-time interactions do not test an adversarially trained system learning to exploit a judge. The results identify protocol-specific deterioration and improvement while leaving general oversight reliability unresolved.

## Key numbers
- Sonnet: 85.26%→78.95%, n=190, adjusted p=.068 (Table 11).
- Panels: 48.96% after debate→44.04% after deliberation, n=386, adjusted p=.022 (Tables 14–15).
- Human in-subtopic: 41.30%→57.61%, n=92, adjusted p=.028 (Table 5).

## Methods and limits
Original human/model protocol experiment, with condition-specific denominators and multiple-test adjustment. Interpret statistical significance from the adjusted value and comparison stage. No universal judge impossibility result follows.
