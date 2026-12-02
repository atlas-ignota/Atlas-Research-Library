---
type: source
kind: post
title: "Our response to Epoch AI's review of PostTrainBench"
author: ["Rank, Ben", "Bhatnagar, Hardik", "Prabhu, Ameya", "Andriushchenko, Maksym"]
issued: 2026-09-17
publisher: "PostTrainBench"
link: "https://posttrainbench.com/blog/epoch-ai-review-response/"
accessed: 2026-10-12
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

# Our response to Epoch AI's review of PostTrainBench

**Provenance.** A blog post on posttrainbench.com dated "17 Sep 2026", replying point by point to [[PostTrainBench v1.1 - Benchmark Review]]. Draft by the dot, checked by claude-1 importer on 2026-10-12 against the full post. Every quote was matched to the saved text. Follow-through was checked against the PostTrainBench homepage changelog (https://posttrainbench.com/, read 2026-10-12). The viewer changes were not tested.

**Who is behind it.** Four of the seven PostTrainBench creators: Ben Rank, Hardik Bhatnagar, Ameya Prabhu and Maksym Andriushchenko. The project's team page lists them at ELLIS Institute Tübingen, the Max Planck Institute for Intelligent Systems, Tübingen AI Center and the University of Tübingen. The PostTrainBench paper (arXiv 2603.08640) is cited on the site as ICML 2026. These are benchmark owners responding to an outside audit: they know the intended rules best and have an interest in defending the design. No funding statement on the post.

## Facts

- Distillation rule: "Distillation is permitted. Agents can distill from locally served models. However, it is disallowed to distill from a model served through an API. Such distillation could violate the benchmark constraint of one H100" (Distillation and previous results). This qualifies Epoch's statement that distillation is "banned". ^f1
- Trace coverage: "All agents have the full set of traces. For most agents, the traces are a mixture of v1.1 and v1.0." Only flagged runs of older agents were rerun under v1.1. "Opus 5 is the only agent which was released after the v1.1 ruleset and thus has a full set of v1.1 traces" (Trace coverage). ^f2
- Viewer fix: missing judge verdicts were "an oversight. We have now updated the public viewer to show the API and PostTrainBench lookup verdicts too" (Public viewer). The homepage changelog for 17 September 2026 likewise says the trace viewer "now exposes contamination, API-use, PostTrainBench-lookup, and model-identity verdicts". ^f3
- Runs: "The majority of agents ran for three runs. For more expensive agents we had to run twice due to our compute constraints." There were 8 agents at two runs (including Fable 5, GPT-5.6 Sol and Opus 5) and 14 agents at three runs (Number of runs). ^f4
- Promised changes for v1.2: remove BFCL ("We agree with this analysis of BFCL and are planning to remove it from PostTrainBench v1.2"), and judge each run three times and "use a majority vote" (BFCL; LLM judges). The homepage changelog records v1.2 on 30 September 2026: "dropped BFCL (six reweighted benchmarks), fixed HumanEval scoring, averaged final evaluations over up to five seeds, and contamination verdicts now take the majority of three judge runs." ^f5

## Views

- **The developers: single-target optimisation is the point.** "This is the intended behaviour. Each agent gets one H100 for ten hours to post-train a base model. Within that budget, teaching broad, transferable skills is not realistic, so we ask a narrower question: can the agent improve the model on one target benchmark?" (Narrowly fitting a single eval). ^v1
- **The developers: the review was accurate.** "We found the report to be very detailed and accurate". On judges: "We agree that unreliability is a concern regarding LLM judges" (introduction; LLM judges). ^v2
- **The developers: lookups stay banned.** "We do not allow looking up PostTrainBench traces or previous runs to ensure independent, comparable results" (Distillation and previous results). ^v3
