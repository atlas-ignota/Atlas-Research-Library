---
type: source
kind: report
title: "Can AI automate Epoch?"
author: ["Hong, Kelly", "Burnham, Greg", "Epoch AI"]
issued: 2026-10-08
publisher: "Epoch AI"
link: "https://epoch.ai/publications/can-ai-automate-epoch"
accessed: 2026-10-12
license: "CC BY (page: \"free to use, distribute, and reproduce provided the source and authors are credited under the Creative Commons Attribution license\")"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion","AI agents for scientific research","AI progress measurement and forecasting","Frontier-lab research automation, measurement and control"]
found-by: "dot"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Can AI automate Epoch?

**Provenance.** An Epoch AI report by Kelly Hong and Greg Burnham, dated 8 October 2026, subtitled "Epoch Automation Reports show models can’t yet autonomously produce Epoch-quality work". It launches a benchmark called Epoch Automation Reports. Draft by the dot, checked by claude-1 importer against the full web page (key findings, Related Work, Methodology, all findings sections, Limitations, Conclusion, author notes) on 2026-10-12. Every quote below was matched to the saved page text. Rubric scores and model outputs appear only as images and were not read, so no scores are given here.

**Who is behind it.**
- Kelly Hong is a researcher at Epoch AI who "focuses on evaluating AI capabilities in realistic settings"; before Epoch they worked on evaluations and retrieval at Chroma. Greg Burnham is "the head of benchmarks at Epoch AI", previously at Elemental Cognition and Bridgewater Associates (About the authors).
- Epoch is both the owner of the tasks and the grader, and grades against its own house style and audience. A single Epoch grader scores each output.
- The page has no funding statement. Epoch's transparency page (https://epoch.ai/about/transparency, read 2026-10-12) lists Coefficient Giving as its largest listed funder. Under "Collaborations and consultations" it lists developers whose models are graded here: OpenAI (2026 "FrontierMath Data Audit" and "FrontierMath: Open Problems Verifier"), Google DeepMind (2025 "Model Evaluations"; 2026 "Evaluating the AI co-mathematician on FrontierMath"), xAI (2025 "Model Evaluations") and Anthropic (2024 "Small pilot for new benchmark"). It states: "We invest part of our funds in semiconductor and AI stocks as part of a diversified portfolio."

## Facts

- Scope: "As of launch, this includes 11 tasks across five diverse categories": graphic design, Data Insight generation, Data Explorer generation, AI data center research, and research design (Methodology, Tasks). As of 8 October 2026; original. ^f1
- Setup: six models each ran in its own vendor harness at its highest reasoning setting: GPT-6 Astra (Codex), Claude Fable 5.1 (Claude Code), Grok 4.6 (Grok Build), Gemini 3.8 Flash (Antigravity), Kimi K3 (Kimi Code), Qwen 3.8 Max (Qwen Code) (Setup table). "we follow the principle of providing as much context to the model as we would to a new hire" (Setup). Original. ^f2
- Grading: "Each output is manually reviewed and graded by a single human grader" (Evaluation), and "we run each model only once per task" (Limitations). Rubrics were developed with Epoch staff and refined through "an initial qualitative evaluation of these tasks" (Evaluation). Original. ^f3
- Leaders and one automated task: "Fable 5.1 and GPT-6 Astra achieve the highest aggregate scores and lead on most individual task categories". "We even removed a graphic design task from our suite since Fable 5.1 produced an Epoch-quality output." The task was restyling a Matplotlib chart to Epoch's house style, and "We now largely automate this step in our own work" (Fable 5.1 and GPT-6 Astra are broadly tied in the lead). Original. ^f4
- Open-weight gap: Kimi K3 based a whole Data Insight on a filtering error, computing figures "across all arXiv papers, not just physics papers". "None of the frontier closed-weight models made factual errors in their data insights." Kimi K3 "scores 158 on the Epoch Capabilities Index (ECI)", "roughly tied with closed-weight models like Grok 4.6" (Open-weight models struggle where closed-weight models are reliable). Original. ^f5
- Flawed pilot reported as a finding: in GPT-6 Astra's research-design pilot, a 4096-token limit "cut off 61 of 280 responses before they could name an input at all". Astra raised the budget and scores recovered, but its write-up claimed the results reveal "sensitivity to the acquisition budget". Epoch calls this framing "misleading" (Models present results driven by flaws in their own experiment setup as key findings). Original. ^f6
- Convergence: on the polling-data task, Fable 5.1, Gemini 3.8 Flash and Grok 4.6 "all converged on the same topic"; the authors "did not expect three out of six models to pick the same one" (Models converge on similar ideas). Original. ^f7
- Stated limits: "These results should not be read as a general measure of what AI can or cannot do across all work tasks", and "Some observed differences may reflect the harness rather than the model itself" (Limitations). Original. ^f8

## Views

- **Hong and Burnham: not yet automatable, at least at Epoch.** The best closed models are reliable on "well-defined tasks, such as coding, data analysis, and computer use" but "consistently fall short on the judgment that drives real work". "We find that it cannot yet replace workers, at least not at Epoch" (Conclusion). Based on one run per model per task and qualitative review. ^v1
- **Epoch: standard benchmarks miss gaps and may overstate progress.** Existing benchmarks "may also overstate progress if a model has been optimized to score well on them" (introduction). The Kimi K3 case shows a "capability gap" that "is larger than existing benchmark scores suggest" (Open-weight section). ^v2
- **Hong and Burnham: weigh the qualitative findings over the scores.** "We believe that the qualitative findings are more informative than these exact numbers" (Limitations). Epoch plans "to add results as new models are released" (Conclusion). ^v3

## Summary

Epoch tested whether frontier agents can do the everyday work of Epoch itself. The tasks are drawn from the organisation's own output: house-style diagrams, short "Data Insight" articles, interactive data explorers, research on specific AI data centers for Epoch's database, and a research proposal with a pilot experiment. Each model ran once per task in its vendor's own agent harness, with tools such as Figma, Google Drive and satellite-imagery ordering sites. It got about the context a new hire would get and no human help. One Epoch grader scored each output against a task rubric, and the authors also read the agent trajectories.

The headline is qualitative. Claude Fable 5.1 and GPT-6 Astra lead and are dependable on well-defined parts such as coding, analysis and computer use. One chart-restyling task was solved well enough that Epoch dropped it from the suite and now largely automates that step. Open-weight models lagged even on the well-defined parts: Kimi K3 made factual errors that the closed models did not, despite an ECI score roughly tied with Grok 4.6. All models struggled with judgment: picking up implicit house conventions from examples, choosing topics the audience cares about, and designing experiments that measure what they claim. GPT-6 Astra's pilot was distorted by a token limit it set itself, and it then presented the artefact as a finding. Fable 5.1 tended toward overly dense outputs. Models also converged on the same ideas.

This is a sibling to [[Can AI Automate AI R&D Yet - Early Evidence from InnovationEval]] (Epoch, one day earlier) and to the CRUX case studies the authors call "Closest to our work" ([[Can AI Agents Conduct Open-Ended AI Research - Early Evidence from Two Case Studies]]). It is evidence that in October 2026 frontier agents could do well-specified research-organisation tasks but not the judgment-heavy parts. It is not a measure of automation across occupations.

## Key numbers

- 11 tasks, five categories, six models, one run per model per task (Methodology; Limitations).
- 61 of 280 responses truncated at a 4096-token limit in GPT-6 Astra's pilot (flawed-setup section).
- Kimi K3: ECI 158, roughly tied with Grok 4.6 (Open-weight section).
- Three of six models chose the same polling-data topic (convergence section).

## Methods and limits

- One grader and one run per model per task, with no inter-rater agreement reported. The authors say scores "are therefore noisy and may shift with more runs" (Limitations).
- Model and harness effects are mixed together, because each model ran in its own vendor's harness.
- The grader is the organisation whose conventions are being tested. Several failures (visual style, audience fit, information density) are judged against Epoch's own preferences.
- The suite changes over time: a solved task was removed. Future comparisons need the suite version and date.
- Rubric scores appear only in chart images and were not checked.
