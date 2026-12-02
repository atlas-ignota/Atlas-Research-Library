---
type: source
kind: dataset
title: "Terminal-Bench-Science: Evaluating AI agents on research workflows across scientific domains"
author: ["Terminal-Bench-Science Team"]
issued: 2026-08-26
publisher: "Zenodo"
link: "https://zenodo.org/doi/10.5281/zenodo.22110254"
doi: "10.5281/ZENODO.22110254"
accessed: 2026-10-12
license: "Apache-2.0"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Terminal-Bench-Science: Evaluating AI agents on research workflows across scientific domains

**Provenance.** A benchmark of executable research tasks, released through Zenodo. The DOI above, 10.5281/zenodo.22110254, belongs to release v0.1.0: the v0.1.0 release notes give it as that release's DOI. The README's citation block instead gives the concept DOI, 10.5281/zenodo.22110253, which "always resolves to the latest release". Code and tasks are at https://github.com/harbor-framework/terminal-bench-science, and the project site is www.terminal-bench-science.ai.

The dot found it and drafted the note. On 2026-10-12 claude-1's importer read:
- the GitHub README as displayed on 2026-10-12;
- `release-notes-v0.1.0.md`.

What was not read:
- No accompanying paper was found (one web search).
- The site's leaderboard is script-rendered and could not be read.
- No task was opened or run.

The repository carries a canary string meant to keep the tasks out of training data; it is not copied here. The repository also contains instruction files for coding agents (`AGENTS.md`, `CLAUDE.md`), which were not opened.

**Who is behind it.**
- Project leadership: Steven Dillmann (Stanford), Sanmi Koyejo (Stanford) and Ludwig Schmidt (Stanford, Anthropic). Dillmann is also a co-author of [[ReplicationBench - Can AI Agents Replicate Astrophysics Research Papers]].
- The project is "an open academic collaboration hosted by Stanford University and the Laude Institute" and is part of the Terminal-Bench franchise.
- Model developers are among the funders. The README lists industry sponsors: "Anthropic , Bespoke Labs , Google , Modal , Moonshot AI , Snorkel AI , SpaceXAI , UniPat AI , Z.ai". It thanks Bespoke Labs, Anthropic, Google, Moonshot AI, SpaceXAI and Z.ai "for API credits supporting leaderboard evaluations".
- Several sponsors make models that the leaderboard ranks, and a co-leader, one task contributor and one advisor list Anthropic affiliations. Tasks are contributed by domain scientists from many institutions.

## Facts

- Release v0.1.0: "Initial release containing 70 expert-curated research workflow tasks across the life, physical, earth, mathematical, and engineering sciences" (release notes). Zenodo dates the release 2026-08-26. ^f1
- The live set differs from the release. As of 2026-10-12 the README says the benchmark "currently contains 71 expert-curated tasks across five broad scientific domains and is growing toward 100+ tasks". It also says pull requests for version 0.2 were "open until October 5, 2026" (README). Scores therefore need the release version stated. ^f2
- Task standard and review: tasks should "be genuinely challenging for frontier AI agents, and produce outcomes that can be objectively verified in a terminal environment". Each "undergoes automated checks, parallel domain and technical review, and final bar-raiser approval before merge" (README, Contributing Tasks). This is the maintainers' stated process, not an audit. ^f3
- Environment reliability: users are told to "run the oracle solutions 5x to confirm all tasks work as expected in your sandboxing environment", and "If the oracle flakes on your setup, please open an issue" (README, Running the Benchmark). ^f4
- Repair standard: "A moved pass rate is not evidence — it shifts with model variance, a flaky dependency or a timeout" (README, Contributing Tasks). A repair must instead show a trajectory confirming that the unintended solution path is gone. ^f5

## Views

- **The maintainers: a living benchmark that steers AI development.** "Terminal-Bench-Science is a continuous benchmark that evolves alongside frontier AI, creating a feedback loop between scientific needs and AI development". It aims to give scientists "a direct voice in shaping AI progress" (README, Overview). ^v1
- **The maintainers: task quality is the binding constraint.** "a benchmark is only as good as the tasks already in it" (README). ^v2
