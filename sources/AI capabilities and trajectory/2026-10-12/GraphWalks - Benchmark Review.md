---
type: source
kind: webpage
title: "GraphWalks — Benchmark Review"
author: ["Epoch AI"]
issued: 2026-09-29
publisher: "Epoch AI"
link: "https://epoch.ai/benchmarks/graphwalks/review"
accessed: 2026-10-12
license: "CC BY (page: \"free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license\")"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Benchmark review verdicts and repairs"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# GraphWalks — Benchmark Review

**Provenance.** An Epoch AI Benchmark Review of OpenAI's GraphWalks long-context benchmark: "Reviewed: Sep. 29, 2026", "Benchmark creator: OpenAI", verdict "Verified". Epoch's citation title is simply "GraphWalks". Draft by the dot, checked by claude-1 importer on 2026-10-12 against the full review page (Interpretation, Task Analysis, Elicitation and Scaffolding, Limitations, rubric, Disclaimer, notes). Every quote was matched to the saved text. Epoch's verifier code was not seen or run. The rubric framework is described in [[Benchmark Reviews documentation - Methodology]].

**Who is behind it.** Epoch AI; no reviewer names are given. The benchmark is OpenAI's. Epoch's transparency page (https://epoch.ai/about/transparency, read 2026-10-12) lists OpenAI under "Collaborations and consultations" for 2024–2026 ("Developing the FrontierMath benchmark", a 2026 "FrontierMath Data Audit" and the "FrontierMath: Open Problems Verifier"); its FAQ says Epoch receives funding from and has contracts with "large AI companies". The review does not mention this relationship. No developer response is linked: "We attempted to reach out to the benchmark developer prior to launch" (Disclaimer).

## Facts

- Answer keys hold up: "an independent solver reproduced the stated answer for all 1,150 tasks" (opening); "We built a Python verifier and found that all tasks had the correct answer key" (Task Analysis). As of 29 September 2026; original. ^f1
- Task shape: synthetic directed graphs of hexadecimal hashes, asking for a breadth-first search to a given depth or for a node's parents. "The inputs range in size from 2,709 to 1,748,364 characters (median 110,284)". The over-128k subset "consists of 200 prompts at 256k tokens and 200 prompts at 1M tokens". OpenAI reports four numbers, with "BFS <128k (this is the most commonly reported score)" (Task Analysis). ^f2
- Scoring: the metric is F1 over returned nodes and "should not be interpreted as the fraction of tasks solved correctly". Because the data are synthetic, "a high score may not translate to real-world capabilities that require additional capabilities and reasoning, such as large-codebase work" (Interpretation). ^f3
- Setup: "the model gets the task prompt with no system prompt and no tool access", with "a 1M-token context input and up to 128k output tokens, with no compaction". Tools are excluded "because it would change the construct tested from long-context processing to the ability to run a BFS/parents algorithm" (Elicitation and Scaffolding; note 5). ^f4
- Limitations: "Earlier versions contained 24 incorrect parent labels (where the root node was incorrectly included) and less explicit BFS wording". The fix "was documented in the changelog, but not given a version bump". "All prompts and solutions are public." Long BFS answers can exceed output caps, "e.g., GPT-4.1’s 32,768-token output limit", though "The <128k slice is not affected by this" (Limitations). ^f5

## Views

- **Epoch: what a high score shows.** "A high score is evidence that a model can understand graph relationships over a long input and retrieve the queried nodes." BFS tasks need more multi-step processing, while parents tasks "primarily reward long-context retrieval" (Interpretation). ^v1
- **Epoch: easy to extend.** "as models’ context windows increase, it will be easy to increase task size to test their capability and programmatically verify solutions" (Interpretation). ^v2

## Methods and limits

- The unversioned change to labels and wording matches the rubric's own example of a consistency problem ("Scorer, instructions, or ground truth changed without a version bump"). The review does not say whether published leaderboard results mix the old and new versions, and the verdict stays Verified.
- Answer-key verification covers the whole dataset. It does not audit any historical model run or the models' reported scores.
