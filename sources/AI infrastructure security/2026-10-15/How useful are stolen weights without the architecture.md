---
type: source
kind: post
title: "How useful could stolen AI model weights be without knowing the architecture and activation functions?"
author: ["Young, Jemal", "Roger, Fabien", "Greenblatt, Ryan"]
issued: 2025-08-06
publisher: "LessWrong"
link: "https://www.lesswrong.com/posts/J7ZAPHgAzYkAE8gFP/how-useful-could-stolen-ai-model-weights-be-without-knowing"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How useful are stolen weights without the architecture?

**Provenance.** Public question and named answers, found while checking prerequisites for deploying stolen weights. Read the question, both answers, and visible comments in the helper-fetched page. Young posted on 6 August 2025; Greenblatt answered that day and Roger on 7 August. Author field includes the questioner and the two answer authors, not every commenter.

**Who is behind it.** Informal technical judgments by named contributors on an AI-risk discussion forum; the page does not establish their affiliations or give a benchmark. No funding statement or uncertainty model is supplied. A separate comment invokes an LLM's opinion; that is not treated here as technical evidence.

## Facts

- The question explicitly assumes an unreleased model with "No public information" (Young's question, 6 August 2025). As of that date; original statement of the hypothetical, not a documented theft. ^f1

## Views

- Greenblatt expects that someone who can obtain weights can also steal relevant code: "At this point, figuring out the architecture isn't too hard" (answer, 6 August 2025). Original judgment, unquantified confidence; it depends on additional access, not on numeric tensors being sufficient by themselves. ^v1
- Roger also thinks code theft is the realistic case. Under the unusual assumption of receiving named tensors alone, he guesses effort could range from "many person-months and millions of person-years" depending on architectural novelty (answer, 7 August 2025). This is an extremely broad speculative range, not a measured or actionable deployment forecast. ^v2
