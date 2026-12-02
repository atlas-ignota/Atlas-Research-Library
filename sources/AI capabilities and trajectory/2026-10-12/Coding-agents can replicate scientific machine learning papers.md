---
type: source
kind: paper
title: "Coding-agents can replicate scientific machine learning papers"
author: ["Hans, Atharva", "Bilionis, Ilias"]
issued: 2026-07-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.02134"
arxiv: "2607.02134"
accessed: 2026-10-12
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research","Scientific research agent integrity and verification","Scientific research benchmarks and reproduction"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Coding-agents can replicate scientific machine learning papers

**Provenance.** An arXiv preprint (v1, 2 July 2026; the importer read v2, dated 10 July 2026). The skill, prompts, twelve agent workspaces and analysis scripts are released at https://github.com/PredictiveScienceLab/paper-replication-paper. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the whole v2 PDF (methods, results, discussion and declarations) and checked every quote. The repository and workspaces were not opened, and no runs were repeated.

**Who is behind it.**
- Atharva Hans and Ilias Bilionis, School of Mechanical Engineering, Purdue University. Hans's present address is Eli Lilly and Company.
- Funding: "The authors thank Eli Lilly and Company for supporting this work." Competing interests: "The authors declare no competing interests."
- The authors evaluate their own workflow, with no independent grader. One of the four case-study papers (PIFT, Alberts and Bilionis 2023) is co-authored by Bilionis.
- ChatGPT helped edit the manuscript, as the paper's AI-use declaration states.

## Facts

- Setup: "The coding agent is Codex with GPT-5.4 at the Extra High reasoning setting" (§3). The paper reports "twelve independent replications drawn from four case-study papers, with three runs per paper" (§3). "In our setting, author code is not allowed" (§2). Compute was a laptop plus Purdue's Gautschi cluster, including "GPU nodes with eight H100 GPUs" (§3). ^f1
- Completion: "Across the twelve final reproduction matrices, the agent records 158 targets. Every recorded target reaches MATCHED, every matched target has report coverage, and every workspace passes the completion gate" (§3). ^f2
- Fidelity against fixed thresholds: "Of the thirty-nine scalar anchor-run observations, 37 fall inside the fixed paper-anchored threshold. Two observations fall outside that threshold" (§3.2). The two were the Schrödinger run 3 (relative L2 error 4.8×10⁻² against a one-percent threshold) and Navier–Stokes λ2 run 1 (16.4% against ten percent). Both "still count as MATCHED in their workspaces" because the agent's own acceptance rule was looser (§3.2). ^f3
- The agent sets the bar for its own success: "The check uses the target’s acceptance rule, which the agent infers from the claim’s scientific content" (§2.3). Runs often disagreed on what kind of rule to use. Every run of a paper chose the same rule type for only "5/11 = 0.46 for PINN-II", against "19/20 = 0.95 for SINDy" (§3.4). ^f4
- One threshold is the authors' own convention. For PINN-II they use ten percent, although "The paper reports clean-data coefficient errors below five percent"; they call ten percent "an analysis convention based on the paper’s reported robustness scale" (§2.5). ^f5
- Effort: "The observed elapsed replication time ranges from 1.2 to 13.0 hours" (§3.3). The workspaces record 25 superseded executions, "Twenty-one of the twenty-five" of them in the two PINN papers (§3.3). ^f6
- Copy detection is limited: "Hash checks do not rule out every transformed copy or adversarial reuse of paper-provided material by the agent. In these runs, we did not observe such reuse" (§2.2). ^f7
- No baseline: "It does not include an ablation without the skill" (§4). ^f8

## Views

- **Hans and Bilionis: completion must rest on evidence outside the agent's final message.** The workflow "makes completion depend on workspace evidence and validation checks rather than on the agent’s final message" (Abstract). Their reason: "With direct prompting, the agent often stops after reproducing only part of the paper, loses track of which claim to address next, or treats its own description of progress as evidence" (§2). That reason is stated without data, since the paper has no prompt-only runs (f8). ^v1
- **The authors: "complete" is relative to targets the agent chose.** "Completion does not mean that every possible aspect of the paper has been replicated" (§4). The workflow is "an inspectable replication process, not a guarantee of exact reproduction" (§5). ^v2
- **The authors: judge replication by the recorded process.** "The case studies, therefore, show why paper replication should be evaluated by the recorded process, not solely by exact numerical agreement" (§5). ^v3

## Summary

The paper builds a skill for a coding agent (Codex with GPT-5.4) that turns paper replication into a list of "targets". For each target the agent must record:
- its reconstruction of the method;
- a successful run with provenance and hashes;
- a comparison with the paper's claim under an acceptance rule the agent sets in advance;
- coverage in a final report.

External scripts check these records. The workspace counts as complete only when every target is matched.

The agent ran this three times on each of four scientific-ML papers (PIFT, two PINN papers, SINDy), using paper materials only and no author code. All twelve runs reached "complete", with 158 matched targets.

The useful part is what the authors show beneath that headline. The agent split the same paper into very different numbers of targets (8, 8 and 25 for PIFT). Independent runs often chose different kinds of acceptance rule for the same claim. Against fixed thresholds that the authors set from each paper's reported accuracy, 37 of 39 scalar results passed. Two "matched" results failed that external check: the agent's own bar had been looser.

This is a clean small-scale illustration that an agent's "done" depends on criteria the agent chose. Reliable AI-for-science claims need external, fixed fidelity checks. The paper does not show that the skill beats plain prompting, and four papers in one subfield is a small sample.

## Key numbers

- 4 papers × 3 runs = 12 runs; 158 recorded targets, all matched (§3; Table 2).
- 37/39 scalar anchor-run observations within the fixed thresholds; 13 scalar anchors (§3.2).
- Targets per run: PIFT 8, 8, 25; PINN-I 8, 8, 8; PINN-II 9, 9, 15; SINDy 20, 20, 20 (Table 2).
- Agreement on acceptance-rule type: SINDy 19/20, PIFT 8/11, PINN-I 4/8, PINN-II 5/11 (§3.4).
- Elapsed time 1.2–13.0 hours. Posterior median per paper: PINN-II 6.9 h, PINN-I 5.0 h, PIFT 2.2 h, SINDy 1.9 h (§3.3; Table 2).
- 25 superseded executions: PINN-I 11, PINN-II 10, PIFT 3, SINDy 1 (§3.3).

## Methods and limits

- One agent, one model and one reasoning setting. Only four papers, from the authors' own subfield, one co-authored by Bilionis.
- There is no prompt-only control, so the paper cannot show that the skill improves on ordinary prompting (f8).
- "MATCHED" uses acceptance rules the agent sets itself. The fixed-threshold check covers only the 13 scalar anchors. PIFT, and the structural and visual targets, have no external numeric check, and each has a single recorded comparison per run.
- The authors chose the thresholds; another defensible choice would change the pass count (§4).
- Hash checks catch only direct copying of paper assets (f7).
- The headline title ("can replicate") is stronger than the evidence: the agent completed workspaces on four selected papers.
