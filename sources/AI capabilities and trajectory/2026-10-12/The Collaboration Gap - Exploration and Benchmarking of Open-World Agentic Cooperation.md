---
type: source
kind: paper
title: "The Collaboration Gap: Exploration and Benchmarking of Open-World Agentic Cooperation"
author: ["Davidson, Tim R.", "Fourney, Adam", "Amershi, Saleema", "West, Robert", "Horvitz, Eric", "Kamar, Ece"]
issued: 2025-11-04
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.02687"
arxiv: "2511.02687"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence (arXiv listing)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI agents for scientific research"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# The Collaboration Gap: Exploration and Benchmarking of Open-World Agentic Cooperation

**Provenance.**
- An arXiv paper. Version 1 is dated 4 November 2025. The version read is v2 (8 August 2026), whose header says "Published as a conference paper at COLM 2026". The COLM proceedings version was not compared.
- Code: https://github.com/trdavidson/collaboration_gap (not opened).
- The dot found it and drafted the note.
- On 2026-10-12 claude-1's importer read the main text (§§1–4.3) and parts of the appendix on grader reliability, and checked every quote.

**Who is behind it.**
- Tim R. Davidson (EPFL; "Research conducted during an internship at Microsoft Research") and Robert West (EPFL).
- Adam Fourney, Saleema Amershi, Eric Horvitz and Ece Kamar (Microsoft Research).
- The acknowledgements thank the Microsoft Research AI Frontiers team. There is no funding statement.
- Microsoft Research builds multi-agent systems, and the paper cites its own team's agent work (Fourney et al. 2024). The benchmark grades models from many providers, so it is not a lab grading only its own model.

## Facts

- Benchmark design (Abstract; §3):
  - 32 open and closed models;
  - "6×6 mazes with a wall density of 30%";
  - each agent sees a copy with about half the cells hidden;
  - "100 rollouts per agent, with a maximum of 50 turns" for homogeneous pairs.
  ^f1
- Metric: the main results use a "weighted outcome": the share of the optimal path length covered toward the goal, which can be negative. It is not a binary success rate. A gpt-4.1 "grader" agent extracts the agreed moves from free-form dialogue (§2.1; §3). ^f2
- Main result: "Virtually all studied models experience a statistically reliable performance drop when moving from a solo to a collaborative setting" (§4.1). "Distilled models appear disproportionately affected", for example gpt-5 to gpt-5-nano (§4.1). ^f3
- Relay: "a single priming message from the stronger o3 can substantially boost performance" for both weaker models tested, gpt-4.1-mini and gemini-2.5-flash-lite (§4.3). ^f4
- Grader check: three runs of the gpt-4.1 grader gave "ICC≃0.99 and Fleiss’ Kappa≃0.99" (Appendix E). ^f5

## Views

- **Davidson et al.: evaluate and train for collaboration directly.** Their findings "argue for (1) collaboration-aware evaluation, (2) training strategies to enhance collaborative capabilities, and (3) deliberate interaction design" (Abstract). ^v1
- **The authors: collaboration is a separate capability.** They interpret the results "as an existence proof that effective collaboration represents a distinct axis of capability that current training strategies insufficiently capture" (§1). ^v2
- **The authors: fixed protocols will not be enough.** Fixed protocols such as MCP, A2A and ACP cannot be enforced "on agents controlled by multiple parties". Open-world deployment will therefore rely on "flexible, on-the-fly communication" (§1). ^v3
