---
type: source
kind: dataset
title: "SWE-bench Pro V2"
author: ["Scale AI"]
issued: 2026-09-22
publisher: "Scale AI (GitHub repository scaleapi/SWE-bench_Pro-os)"
link: "https://github.com/scaleapi/SWE-bench_Pro-os/blob/31a20c751b0bd56db6510ce7d4d3c269c5b7c72b/v2/README.md"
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

# SWE-bench Pro V2

**Provenance.**
- This is the `v2/README.md` release documentation in Scale AI's public SWE-bench Pro repository, pinned to commit 31a20c7.
- The date comes from that commit (22 September 2026, message "SWE-bench Pro V2 (v2.0.0)") and from the repository's News entry "(9/22) **SWE-Bench Pro V2 released.**". The commit lists an AI coding assistant as co-author.
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the raw v2 README and the top-level README at the same commit.
- `v2/GATE.md`, the task files and the tooling were not opened, and nothing was run.
- The original benchmark paper is Deng et al., arXiv:2509.16941 (cited in the README; not read here).

**Who is behind it.**
- Scale AI builds and maintains SWE-bench Pro. It also runs the public leaderboard and a "Commercial (Private) Leaderboard" (top-level README).
- This is the maintainer describing and validating its own repaired benchmark. Scale has an interest in the benchmark staying in use after OpenAI's July 2026 audit of v1 ([[Separating signal from noise in coding evaluations]]). The README does not mention that audit.
- A News entry from 18 May says: "We have identified some issues with the leaderboard and are currently working on addressing them."

## Facts

- Scope: "V2 is the validated public split of SWE-bench Pro: **642 tasks across 11 repositories**", each a self-contained Harbor task with verifier, reference solution and public container image. The release also includes the HARD-51 subset and locked-protocol tooling. The original 731 tasks remain available as HuggingFace config `v1` (v2 README, opening). Self-description by the maintainer. ^f1
- Changes from v1: "731 -> 642 tasks: 89 dropped after review". "529 problem statements rewritten so that every graded assertion traces back to a sentence in the text", and each correction was "implemented blind by a second engineer". On the verifier side, "214 test patches and 38 gold patches revised", and 211 images received dependency fixes (What changed from v1). ^f2
- Locked protocol: the agent phase is offline, and `--allow-agent-host` "whitelists only the model endpoint". Setup and verifier phases keep normal network access. "The verifier never runs in the agent's sandbox": captured diffs are re-graded on a pristine image, and users should "Report the re-graded number; publish both". There is a "**50-minute budget per task**" (The locked protocol). ^f3
- Release gate: the reference patch resolves 642/642 tasks, and the empty patch leaves "**642 / 642** tasks unresolved (0 spurious passes)". Some infrastructure retries were needed after Modal sandbox errors (Release gate for this tree). ^f4
- HARD-51: "The 51 tasks failed by at least two of five model families (Claude Opus 5, GLM-5.3, Kimi-K3, Inkling, Gemini 3.8 Flash) under this protocol, minus three tasks later found ambiguous" (HARD-51). ^f5

## Views

- **Scale AI: HARD-51 discriminates better.** "Scores on it separate frontier models far better than the full set does" (HARD-51). The README gives no supporting data. ^v1
- **Scale AI: trust only after probing.** Users should "Probe before you trust" the sandbox, using the provided network and git-history probes (The locked protocol). ^v2

## Methods and limits

- The reference-patch and empty-patch checks show the verifiers can tell a gold patch from no patch. They do not show that the tests accept other correct solutions or reject plausible wrong ones, which were the main defects in OpenAI's v1 audit.
- HARD-51 was selected on the failures of five named model families, so it may favour models from other families.
- No independent audit of V2 was found in this session.
